---
description: "Use when writing or editing SQL queries, PostGIS spatial functions, Supabase database calls, or schema changes. Covers PostGIS prefix rules, SRID handling, and prod/dev safety."
applyTo: "sql/**"
---
# Supabase & PostGIS Query Rules

## PostGIS Function Prefix

Always use `extensions.ST_*` — never `public.ST_*` or bare `ST_*`:

```sql
-- Correct
SELECT extensions.ST_AsText(way) FROM project_properties;
SELECT extensions.ST_Transform(way, 4326) FROM kyng_areas;

-- Wrong — will fail silently or error
SELECT ST_AsText(way) FROM project_properties;
SELECT public.ST_Transform(way, 4326) FROM kyng_areas;
```

## Prod vs Dev Safety

- **Never write to prod** — all INSERT/UPDATE/DELETE go through `supabase-dev`
- Prod project ref: `oiwbamoupmoudqwautha` (read-only)
- Dev project ref: `swyytxokzdqqitszxaep` (read/write)

## SRID Reference

**Dev (all SRID 7844 / GDA2020):** `kyng_areas`, `community_areas`,
`project_addresspoints`, `project_properties`, `project_proways`,
`project_waypoints`, `project_area`

**Prod (mixed):**

| Table | SRID |
|-------|------|
| `address_point_extract_wgs84` | 4326 |
| `communities` | 3857 |
| `community_areas` | 7844 |
| `kyng_areas` | 3857 |

Use `extensions.ST_Transform()` when joining across tables with different SRIDs:

```sql
SELECT a.*, k.kyng
FROM address_point_extract_wgs84 a
JOIN kyng_areas k
  ON extensions.ST_Contains(
       extensions.ST_Transform(k.way, 4326),
       a.way
     );
```

## Column Naming

- Use lowercase for all column names
- Use snake_case for multi-word names
