# QGIS Automation Tool — Implementation Plan

## Overview

A command-line Python tool that:
1. Prints all print layouts in a QGIS project to PDF
2. Exports all `*_property_view` layers to CSV
3. Pairs each PDF with its corresponding CSV and packages them into ZIP files
4. Optionally reduces PDF file sizes using Ghostscript or Qpdf

---

## 1. Technology Stack

| Concern | Technology | Rationale |
|---|---|---|
| QGIS automation | PyQGIS (standalone) | Native API; no GUI required |
| PDF compression | Ghostscript (primary) + Qpdf (secondary) | Complementary strengths (see §5) |
| ZIP packaging | Python `zipfile` (stdlib) | No extra dependency |
| CLI interface | Python `argparse` | Lightweight, scriptable, no framework needed |
| Configuration | YAML (`PyYAML`) | Human-readable, supports complex structures |
| Logging | Python `logging` (stdlib) | Structured, file + console output |

**No JavaScript is needed here.** JavaScript (Node.js) would be appropriate if a web-based trigger or UI were required. A pure Python implementation is the right tool for a server-side CLI pipeline.

---

## 2. Naming Convention (Critical Assumption)

For pairing to work automatically, layouts and layers must share a common key prefix:

```
Layout name:  Maplewood_layout   (or just "Maplewood")
Layer name:   Maplewood_property_view
              ─────────
              Pairing key: "Maplewood"
```

The tool will derive the key by:
- **From a layout**: stripping a configurable suffix (e.g. `_layout`, `_map`)
- **From a layer**: stripping `_property_view`

If a layout has no matching layer (or vice versa), the tool logs a warning and exports the item unpaired (solo ZIP).

A `--name-map` flag can provide an explicit JSON mapping for projects that don't follow the convention.

---

## 3. Project Structure

```
qgis_exporter/
├── main.py                  # CLI entry point
├── config.yaml              # Default configuration
├── qgis_exporter/
│   ├── __init__.py
│   ├── qgis_runner.py       # QGIS initialisation (headless)
│   ├── layout_exporter.py   # Print layout → PDF
│   ├── layer_exporter.py    # *_property_view layer → CSV
│   ├── pdf_optimizer.py     # Ghostscript / Qpdf compression
│   ├── packager.py          # PDF + CSV → ZIP pairs
│   └── utils.py             # Logging, path helpers
├── tests/
│   ├── test_layout_exporter.py
│   ├── test_layer_exporter.py
│   └── test_pdf_optimizer.py
├── requirements.txt
└── README.md
```

---

## 4. Module Design

### 4.1 `main.py` — CLI Entry Point

```
Usage:
  python main.py [OPTIONS] PROJECT_FILE

Options:
  --output-dir DIR          Where to write ZIP files (default: ./output)
  --layout PATTERN          Glob pattern to filter layouts (default: all)
  --no-compress             Skip PDF compression
  --compressor [gs|qpdf]    Choose compression engine (default: gs)
  --gs-preset [screen|ebook|printer|prepress]
                            Ghostscript PDFSETTINGS preset (default: ebook)
  --gs-dpi INT              Override DPI for Ghostscript (default: preset-defined)
  --qpdf-level [1-9]        Qpdf object-stream compression level (default: 9)
  --keep-intermediates      Retain uncompressed PDFs and loose CSVs after zipping
  --name-map FILE           JSON file mapping layout names to layer names
  --log-file FILE           Write log to file in addition to stdout
  --workers INT             Parallel compression workers (default: 2)
  -v, --verbose             Debug logging
```

### 4.2 `qgis_runner.py` — Headless QGIS Initialisation

QGIS must be initialised before any PyQGIS objects can be used. On a server this requires:

```python
import os, sys
from qgis.core import QgsApplication

def init_qgis(qgis_prefix: str) -> QgsApplication:
    """
    qgis_prefix is the QGIS install path, e.g.:
      Linux:   /usr
      macOS:   /Applications/QGIS.app/Contents/MacOS
    Read from config or QGIS_PREFIX_PATH env var.
    """
    os.environ.setdefault("QGIS_PREFIX_PATH", qgis_prefix)
    app = QgsApplication([], False)          # False = no GUI
    app.initQgis()
    return app

def shutdown_qgis(app: QgsApplication) -> None:
    app.exitQgis()
```

**Deployment note:** `QGIS_PREFIX_PATH` must be set in the server environment (`.env` file, systemd unit, or Docker ENV). The full QGIS package must be installed — not just `qgis-server`.

### 4.3 `layout_exporter.py` — Print Layout → PDF

```python
from qgis.core import (
    QgsProject, QgsLayoutExporter, QgsPrintLayout
)
from pathlib import Path

def export_layouts(
    project_path: str,
    output_dir: Path,
    layout_filter: str = "*",
) -> dict[str, Path]:
    """
    Returns {layout_key: pdf_path} for each exported layout.
    """
    project = QgsProject.instance()
    project.read(project_path)

    results = {}
    for layout in project.layoutManager().printLayouts():
        if not fnmatch(layout.name(), layout_filter):
            continue

        key = derive_key(layout.name())   # strips _layout suffix etc.
        pdf_path = output_dir / f"{key}.pdf"

        exporter = QgsLayoutExporter(layout)
        settings = QgsLayoutExporter.PdfExportSettings()
        # Honour layout's own DPI; can be overridden via settings.dpi
        result = exporter.exportToPdf(str(pdf_path), settings)

        if result == QgsLayoutExporter.Success:
            results[key] = pdf_path
        else:
            log.error(f"Layout '{layout.name()}' export failed: {result}")

    return results
```

**Key consideration:** `QgsLayoutExporter.PdfExportSettings` exposes `dpi`, `rasterizeWholeImage`, and `forceVectorOutput`. For large cartographic PDFs, keep `forceVectorOutput=True` and leave rasterisation off — this produces larger but higher-quality files that compress better with Ghostscript.

### 4.4 `layer_exporter.py` — `*_property_view` → CSV

```python
from qgis.core import QgsProject, QgsVectorFileWriter, QgsCoordinateTransformContext

def export_property_view_layers(
    project_path: str,
    output_dir: Path,
) -> dict[str, Path]:
    """
    Returns {layer_key: csv_path} for each exported layer.
    """
    project = QgsProject.instance()
    # Project already loaded by layout_exporter; load only if not yet loaded

    results = {}
    for layer in project.mapLayers().values():
        if not layer.name().endswith("_property_view"):
            continue

        key = layer.name().removesuffix("_property_view")
        csv_path = output_dir / f"{key}.csv"

        opts = QgsVectorFileWriter.SaveVectorOptions()
        opts.driverName = "CSV"
        opts.fileEncoding = "UTF-8"

        error, msg = QgsVectorFileWriter.writeAsVectorFormatV3(
            layer, str(csv_path),
            QgsCoordinateTransformContext(), opts
        )
        if error == QgsVectorFileWriter.NoError:
            results[key] = csv_path
        else:
            log.error(f"Layer '{layer.name()}' export failed: {msg}")

    return results
```

**Note:** Use `writeAsVectorFormatV3` (QGIS ≥ 3.20). For earlier versions, fall back to `writeAsVectorFormat`.

### 4.5 `pdf_optimizer.py` — PDF Compression

See §5 for the full Ghostscript vs Qpdf analysis. The module wraps both:

```python
import subprocess
from pathlib import Path
from concurrent.futures import ThreadPoolExecutor

def optimize_with_ghostscript(
    input_pdf: Path,
    output_pdf: Path,
    preset: str = "ebook",      # screen | ebook | printer | prepress
    extra_args: list[str] = [],
) -> bool:
    cmd = [
        "gs",
        "-sDEVICE=pdfwrite",
        f"-dPDFSETTINGS=/{preset}",
        "-dCompatibilityLevel=1.7",
        "-dNOPAUSE", "-dQUIET", "-dBATCH",
        f"-sOutputFile={output_pdf}",
        *extra_args,
        str(input_pdf),
    ]
    result = subprocess.run(cmd, capture_output=True)
    return result.returncode == 0

def optimize_with_qpdf(
    input_pdf: Path,
    output_pdf: Path,
    compression_level: int = 9,
) -> bool:
    cmd = [
        "qpdf",
        "--object-streams=generate",
        f"--compress-streams=y",
        f"--stream-data=compress",
        "--recompress-flate",
        f"--compression-level={compression_level}",
        "--linearize",            # web-optimised / fast open
        str(input_pdf),
        str(output_pdf),
    ]
    result = subprocess.run(cmd, capture_output=True)
    return result.returncode == 0

def optimize_batch(
    pdf_map: dict[str, Path],
    engine: str,
    workers: int = 2,
    **kwargs,
) -> dict[str, Path]:
    """Returns {key: optimised_pdf_path}."""
    optimised = {}
    fn = optimize_with_ghostscript if engine == "gs" else optimize_with_qpdf

    with ThreadPoolExecutor(max_workers=workers) as pool:
        futures = {
            pool.submit(fn, path, path.with_stem(path.stem + "_opt"), **kwargs): key
            for key, path in pdf_map.items()
        }
        for future, key in futures.items():
            if future.result():
                optimised[key] = ...  # swap in optimised path
    return optimised
```

### 4.6 `packager.py` — PDF + CSV → ZIP Pairs

```python
import zipfile
from pathlib import Path

def build_pairs(
    pdf_map: dict[str, Path],
    csv_map: dict[str, Path],
) -> tuple[dict[str, tuple], list[str], list[str]]:
    """
    Returns:
      pairs      {key: (pdf_path, csv_path)}
      unmatched_pdfs   [keys with no CSV counterpart]
      unmatched_csvs   [keys with no PDF counterpart]
    """
    all_keys = set(pdf_map) | set(csv_map)
    pairs, solo_pdf, solo_csv = {}, [], []
    for key in all_keys:
        if key in pdf_map and key in csv_map:
            pairs[key] = (pdf_map[key], csv_map[key])
        elif key in pdf_map:
            solo_pdf.append(key)
        else:
            solo_csv.append(key)
    return pairs, solo_pdf, solo_csv

def package_pairs(
    pairs: dict[str, tuple],
    output_dir: Path,
) -> list[Path]:
    """Creates one ZIP per paired key; returns list of ZIP paths."""
    zips = []
    for key, (pdf, csv) in pairs.items():
        zip_path = output_dir / f"{key}.zip"
        with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_DEFLATED) as zf:
            zf.write(pdf, pdf.name)
            zf.write(csv, csv.name)
        zips.append(zip_path)
    return zips
```

---

## 5. PDF Compression: Ghostscript vs Qpdf

### Ghostscript

**What it does:** Re-renders the PDF through its own interpreter. Can resample images, subset fonts, and discard metadata.

| Preset | Target DPI | Typical use | Size reduction |
|---|---|---|---|
| `/screen` | 72 | On-screen viewing | Aggressive — ~60–80% reduction |
| `/ebook` | 150 | Tablets / email | Good — ~40–60% reduction |
| `/printer` | 300 | Desktop printing | Moderate — ~20–35% reduction |
| `/prepress` | 300 + colour managed | Press output | Conservative |

**Pros:**
- Largest achievable file-size reductions
- Downsamples embedded raster images (aerial/satellite tiles, scanned insets)
- Subsets and merges duplicate fonts
- Widely available; installable on all server platforms

**Cons — critical for QGIS PDFs:**
- **Rasterises complex vector content.** QGIS PDFs use PDF operators for vector geometries (polygons, lines, labels). Ghostscript may flatten these to a raster image, destroying crispness at zoom
- **Can break PDF layers** (Optional Content Groups) that QGIS embeds per-layer
- **Colour space shifts** if a colour profile is embedded in the QGIS layout
- Slow on very large PDFs (single-threaded)
- Output is not idempotent; re-running changes the file

**Mitigation:** Add `-dVECTORIMAGE` or use `/printer` preset rather than `/ebook` for map PDFs to reduce rasterisation risk. Always compare output visually before deploying a preset to production.

### Qpdf

**What it does:** Structurally transforms the PDF without re-interpreting it. Recompresses object streams, linearises the file, optimises cross-reference tables.

**Pros:**
- **Lossless and PDF-faithful.** Vector geometry, layers, and colour profiles are preserved exactly
- **Fast** — operates on the file structure, not pixel data
- **Linearisation** (`--linearize`) enables fast web/server open without downloading the full file
- Safe to run repeatedly; output is deterministic
- Excellent for large PDFs — handles multi-GB files gracefully

**Cons:**
- Smaller reductions than Ghostscript — typically 5–25%
- Does not downsample raster images (aerial photography tiles won't shrink)
- Less universally installed than Ghostscript (but available in all major package managers)

### Recommendation: Two-Phase Strategy

```
Phase 1 — Always run Qpdf
  lossless, fast, safe
  Handles PDF structure, linearisation, stream recompression

Phase 2 — Optionally run Ghostscript (if Phase 1 result still > size threshold)
  Use /printer preset (not /ebook) to limit rasterisation
  Log original vs final sizes for audit trail
  Make this opt-in via --gs-preset flag so the operator can review output
```

This mirrors what Adobe Acrobat's "Reduce File Size" does internally — a structural pass followed by selective image downsampling. Using both tools gives you the same two-stage capability from the command line at no licence cost.

---

## 6. Configuration File (`config.yaml`)

```yaml
qgis:
  prefix_path: /usr          # or /Applications/QGIS.app/Contents/MacOS
  project_file: /data/project.qgz

export:
  output_dir: /data/output
  layout_filter: "*"         # glob; e.g. "Parcel_*" to filter layouts
  layout_key_strip: "_layout"
  layer_suffix: "_property_view"
  keep_intermediates: false

compression:
  enabled: true
  engine: gs                 # gs | qpdf | both
  ghostscript:
    preset: printer           # screen | ebook | printer | prepress
    extra_args: []
  qpdf:
    linearize: true
    compression_level: 9

packaging:
  solo_pdfs: warn            # warn | include | skip
  solo_csvs: warn

logging:
  level: INFO
  file: /data/logs/export.log
```

---

## 7. Execution Flow

```
python main.py /data/project.qgz --output-dir /data/output --gs-preset printer

  [1] Init QGIS headless (QgsApplication, no GUI)
  [2] Load project (.qgz / .qgs)
  [3] Export print layouts → uncompressed PDFs in tmp/
  [4] Export *_property_view layers → CSVs in tmp/
  [5] Phase 1: Qpdf structural optimisation on all PDFs
  [6] Phase 2 (if --gs-preset given): Ghostscript on Qpdf output
  [7] Log size before/after for each PDF
  [8] Pair keys: PDF ↔ CSV
      └─ Log warnings for any unmatched items
  [9] Build ZIP archives in output_dir/
 [10] Optionally remove tmp/ intermediates
 [11] Shutdown QGIS
```

---

## 8. Deployment Considerations

### Server Requirements

```
QGIS ≥ 3.20 (with Python bindings and headless support)
Python ≥ 3.9
ghostscript ≥ 9.54  (apt: ghostscript | brew: ghostscript)
qpdf ≥ 11.0         (apt: qpdf | brew: qpdf)
```

### Docker (Recommended for Reproducibility)

Base image: `qgis/qgis:release-3_36` (official QGIS Docker image with PyQGIS pre-installed).

```dockerfile
FROM qgis/qgis:release-3_36

RUN apt-get update && apt-get install -y \
    ghostscript \
    qpdf \
    python3-yaml \
  && rm -rf /var/lib/apt/lists/*

COPY qgis_exporter/ /app/qgis_exporter/
COPY main.py config.yaml /app/

WORKDIR /app
ENTRYPOINT ["python3", "main.py"]
```

Invoke:
```bash
docker run --rm \
  -v /host/projects:/data \
  qgis-exporter /data/project.qgz --output-dir /data/output
```

### Systemd / Cron

```bash
# crontab entry — run nightly at 02:00
0 2 * * * /usr/bin/python3 /opt/qgis_exporter/main.py \
    /srv/gis/project.qgz \
    --output-dir /srv/exports \
    --log-file /var/log/qgis_exporter.log \
    --gs-preset printer
```

### Environment Variables

```bash
export QGIS_PREFIX_PATH=/usr
export GDAL_DATA=/usr/share/gdal
export PROJ_LIB=/usr/share/proj
```

These must be set before launching the Python process (included in the Docker image automatically).

---

## 9. Implementation Roadmap

| Phase | Deliverables | Effort |
|---|---|---|
| **1 — Scaffold** | Repo structure, CLI skeleton, QGIS init/shutdown, config loading | 0.5 day |
| **2 — Core export** | `layout_exporter.py`, `layer_exporter.py`, pairing logic | 1 day |
| **3 — Compression** | `pdf_optimizer.py` with Qpdf + Ghostscript, size logging | 0.5 day |
| **4 — Packaging** | `packager.py`, final ZIP output, unmatched-item handling | 0.5 day |
| **5 — Testing** | Unit tests with a minimal `.qgz` fixture, mock subprocess calls | 1 day |
| **6 — Docker + docs** | Dockerfile, README, example `config.yaml` | 0.5 day |

**Total estimate: ~4 developer days** for a production-ready v1.

---

## 10. Open Questions to Resolve Before Build

1. **Naming convention confirmed?** Are layout names always `<key>_layout` and layers always `<key>_property_view`? Or is the key derived differently?
2. **QGIS version on the server?** Affects which `writeAsVectorFormat` variant to use.
3. **OS on the server?** Linux (apt/yum) vs macOS changes Ghostscript/Qpdf install paths.
4. **Acceptable PDF quality floor?** This determines which Ghostscript preset to default to. For cadastral/planning maps, `/printer` is usually the minimum acceptable.
5. **Should unmatched items (solo PDF or solo CSV) be included in the output, or treated as errors?**
6. **Do QGIS layouts use PDF layers (Optional Content Groups)?** If yes, Ghostscript requires `-dHaveTransparency` and `-dPreserveOCGOrder` to avoid destroying them.
