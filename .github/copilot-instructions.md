# Project Guidelines

## Overview

BCYCA Maps automates map production and spatial data maintenance for community
fire safety (KYNG program) in NSW, Australia. See [CLAUDE.md](../CLAUDE.md) for
full project context including database schemas, SRIDs, and WMS endpoints.

## Architecture

Three workflows, each with its own QGIS project:

- **Map production** — `scripts/export_layouts.py` exports atlas PDFs from
  `projects/kyng-map-production.qgz` (reads prod DB)
- **Report generation** — `scripts/generate_reports.py` queries Supabase prod
  functions → timestamped CSVs in `output/reports/`
- **Data maintenance** — `scripts/ingest_wfs.py`, `scripts/validate_data.py`
  work against dev DB via `projects/data-maintenance.qgz`

Orchestrator: `scripts/run_production.py [--maps-only] [--reports-only] [--dpi N]`

MCP servers: `qgis-mcp` (QGIS Desktop control), `supabase-prod` (read-only),
`supabase-dev` (read/write).

## Build and Test

```bash
# Environment: OSGeo4W LTR + uv
# No test suite — validate via scripts/validate_data.py against dev DB

# Run production pipeline
python scripts/run_production.py

# Start QGIS MCP (VS Code task "Start QGIS MCP" or):
bash scripts/start-qgis-mcp.sh
```

## Conventions

### Database

- **Never write to prod** — all mutations go through `supabase-dev`
- **PostGIS prefix:** Always use `extensions.ST_*` — not `public.ST_*`
- **Connection host:** Use Supabase transaction pooler
  (`aws-0-ap-southeast-2.pooler.supabase.com:6543`), never the direct host
  (causes QGIS to hang indefinitely)
- **SRID handling:** Dev tables are all SRID 7844 (GDA2020). Prod has mixed
  SRIDs — use `extensions.ST_Transform()` when querying across tables. See
  [CLAUDE.md](../CLAUDE.md) for the full SRID table.

### QGIS / PyQGIS

- Scripts that use PyQGIS (`export_layouts.py`, `create_atlas_layout.py`,
  `extract_styles.py`) run inside QGIS Python or via OSGeo4W shell
- `create_atlas_layout.py` and `extract_styles.py` are meant to run inside
  QGIS via MCP `execute_code` — not standalone
- Set project CRS **after** adding layers (QGIS may auto-reset it)
- Set datum transformations programmatically via `QgsCoordinateTransformContext`
  before changing CRS to avoid blocking dialogs
- Save QGIS projects after each major step — MCP connection drops if QGIS hangs

### Code Style

- Python: snake_case, simple `print()` for logging, errors to `sys.stderr`
- SQL: lowercase column names, `extensions.` prefix for PostGIS
- Map output: PDF at 300 DPI to `output/maps/`, named `{layout_name}.pdf`
- Reports: timestamped CSVs to `output/reports/`

## Critical Pitfalls

1. **QGIS hangs on failed PostGIS connections** — always verify host/port
   before adding layers; test with a single layer first
2. **MCP plugin must be started** — "Start Server" in QGIS before using
   qgis-mcp tools
3. **`None` in CSVs** — convert to empty string, not the string `"None"`
4. **WFS pagination** — `ingest_wfs.py` uses 1000 features/request; respect
   rate limits on NSW Spatial Services endpoints
