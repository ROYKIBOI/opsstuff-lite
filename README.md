# OpsStuff - Regulated Ops & AI-Guardrail Postgres Pack

Multi-tenant PostgreSQL 15+ / Supabase starter built for aviation MRO, UAV/NDT fleets, and inspection-heavy operations - paired with fail-closed RLS, immutable audit logs, and AI-agent handoff rules.

## What Is Inside (v1)
- `sql/01_schema.sql` - Core `workspaces`, `workspace_members`, and append-only `audit_log` tables.
- `sql/02_rls_policies.sql` - Fail-closed Row-Level Security using `security definer` helpers (`set search_path = public`).
- `sql/03_ops_inspection_pack.sql` - Domain pack (`assets`, `inspections`, `defects`), audit triggers, RLS, and `asset_readiness_summary` view.
- `docs/HANDOFF.md` - Invariants and change protocol for AI coding agents.
- `docs/CLI_CHECKS.md` - Copy-paste `psql` verification and rollback checks.

## Lite (Free Repo) vs. Pro Kit
- **Free Lite:** `01_schema.sql` + base `HANDOFF.md` + `README.md` to validate your stack locally.
- **Pro Kit:** Full `02_rls_policies.sql`, `03_ops_inspection_pack.sql`, verification checks, and optional fixed-scope audit support.

## Quick Start
1. Run `01_schema.sql`, `02_rls_policies.sql`, and `03_ops_inspection_pack.sql` in order against your Supabase/Postgres 15+ database.
2. Run the verification queries in `docs/CLI_CHECKS.md`.
3. Keep `docs/HANDOFF.md` updated whenever an AI agent edits migrations.
