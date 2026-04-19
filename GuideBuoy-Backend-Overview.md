# GuideBuoy Backend Overview

## Purpose
This wiki explains how our Supabase backend, Edge Functions, and AI pipelines are structured and how to work with them safely.

---

## Data schema & audit model

For **design principles**, table relationships, validation-view grain, and what is deployed vs roadmap, see [[GuideBuoy Data Schema Reference]] on this wiki (kept in sync with `supabase/migrations` in the PROD repo).

---

## Source of Truth

The backend is now managed via Git:

- Schema & RPC → `supabase/migrations/*.sql`
- Edge Functions → `supabase/functions/*`
- Config → `supabase/config.toml`

The Supabase dashboard is used for:
- logs
- secrets
- verification

---

## Architecture Overview

### 1. Data Layer (Supabase Postgres)
- Tables: cases, documents, extractions, decisions
- RPC functions define reusable backend logic

### 2. Edge Functions
Located in:
Examples:
- run_case_extract_v1 / v2 / v3
- run_case_decision_v1
- evidence_processed_v1 / v2
- run_report_selfserve_v1

These orchestrate:
- AI model calls
- processing pipelines
- tier logic

### 3. AI Processing
- extraction runs
- decision runs
- report generation
- embeddings / vector processing

---

## Tier Separation

We support multiple tiers:

- Tier 0 (free)
- Tier 1 (self-serve report)
- Tier 2 (escalation pack)

Each tier controls:
- which functions can run
- whether evidence is used
- whether decisioning is allowed

---

## Workflow (Safe)

1. Make changes locally (or in Codespaces)
2. Update:
   - migrations for schema/RPC
   - functions for backend logic
3. Commit and push to GitHub
4. Deploy / verify in Supabase

---

## Important Rule

Do NOT make permanent backend changes only in the dashboard.

If it is not in Git, it is not part of the system.