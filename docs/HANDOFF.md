# HANDOFF.md - OpsStuff Guardrails & AI-Agent Rules

## 1. Core Invariants (Never Violate)
- Fail-closed RLS: Every table in `public` (`workspaces`, `workspace_members`, `audit_log`, `assets`, `inspections`, `defects`) must keep `ROW LEVEL SECURITY` enabled.
- No recursive RLS policies: Membership and role checks must go through `public.is_workspace_member()` and `public.has_workspace_role()` (`security definer`, `set search_path = public`).
- Immutable audit trail: `public.audit_log` is append-only via triggers. Never grant `UPDATE` or `DELETE` on `audit_log` to `authenticated` or `anon` roles.
- Deterministic sign-offs: `inspections.signed_off_at` and `inspections.signed_off_by` must either both be `NULL` or both be populated.
- Safe views: Views querying RLS-protected tables must set `with (security_invoker = true)`.

## 2. Current Architecture
- `sql/01_schema.sql`: Core multi-tenant tables (`workspaces`, `workspace_members`, `audit_log`) and owner auto-assignment trigger.
- `sql/02_rls_policies.sql`: Tenant-isolation helper functions and RLS policies.
- `sql/03_ops_inspection_pack.sql`: Domain pack (`assets`, `inspections`, `defects`), audit triggers, RLS policies, and `asset_readiness_summary` view.

## 3. Agent Change Protocol
1. Read `sql/01_schema.sql` through `sql/03_ops_inspection_pack.sql` before proposing migrations.
2. Wrap schema edits in `begin; ... commit;` and include `if not exists` / `drop ... if exists` guards for idempotency.
3. Run the verification queries in `docs/CLI_CHECKS.md` after any change.
4. Log any rejected approach, blocker, or schema decision in Section 4 below before ending a session.

## 4. Decisions & Blockers Log
- [2026-12-19] Initialized OpsStuff v1 core + inspection pack.
- Open blockers: None yet; pending local/Supabase `psql` smoke test.
