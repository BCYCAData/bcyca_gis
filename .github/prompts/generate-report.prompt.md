---
description: "Generate a Supabase report (user status, kits, unconfirmed) as a timestamped CSV"
agent: "agent"
argument-hint: "Report type: status | without-kits | with-kits | unconfirmed | confirmed-no-address"
tools: [supabase-prod/*, edit, execute]
---
Generate a report by querying Supabase prod and saving a timestamped CSV to `output/reports/`.

## Report Types

| Type | Supabase Function | Output |
|------|-------------------|--------|
| `status` | `get_users_status_by_kyng_view` | One CSV per KYNG area |
| `without-kits` | `get_new_users_confirmed_without_kits()` | Single CSV |
| `with-kits` | `get_new_users_confirmed_with_kits()` | Single CSV |
| `unconfirmed` | `get_new_users_unconfirmed()` | Single CSV |
| `confirmed-no-address` | Confirmed users without address | Single CSV |

## Rules

- Query **supabase-prod** (read-only) — never write
- Convert `None` values to empty strings, not the string `"None"`
- Name files: `{report_type}_{YYYYMMDD_HHMMSS}.csv`
- Save to `output/reports/`
