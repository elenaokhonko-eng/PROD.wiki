# GuideBuoy data schema & pipeline reference

This page is the **normative architecture narrative** for GuideBuoy’s Postgres / Supabase layer: design principles, how tables relate, and how the decision pipeline stays auditable. It is **cross-checked** against the checked-in migration snapshot `supabase/migrations/20260314055326_remote_schema.sql` and follow-on RPC migration `20260419140000_get_case_eligibility_self_serve.sql`. When production diverges, update Git first, then refresh this wiki.

**Related wiki pages:** [[Data Model Overview]], per-table pages (e.g. [[cases table]]), and edge function pages ([[run_case_decision v1]], [[run_report_selfserve v1]], [[gemini-task]] / document pipeline, etc.).

**Frontend integration (what to wire in the app):** [[Frontend Integration Handover]] — co-founder walkthrough mapped to Edge Function names, tables, RPC gates, and recording links.

---

## 0. Scope & design principles

1. **Decision loop is forward-looking** — Each decision run is a snapshot given inputs at that time; history is preserved, not rewritten.
2. **Ground truth is never used in live eligibility** — Post-resolution outcomes ([[case outcomes table]], external precedents) inform evaluation, analytics, and offline learning only, not the live eligibility path for an open case.
3. **Learning artefacts are isolated** — Training labels, anonymised exports, and precedent corpora are separated from mutable “current case” fields.
4. **Every mutation of a case is traceable** — Prefer append-only logs (`case_events`, extract/validation/decision runs, document pipeline tables) over silent updates.
5. **Human-provided corrections override model inference** — Intake and explicit user answers win over extracted or inferred fields when they conflict; downstream should record corrections as new rows/events, not overwrites of testimony.

---

## 1. Schema source of truth & important corrections

| Topic | Deployed behaviour (migrations) | Documentation pitfall to avoid |
|--------|----------------------------------|----------------------------------|
| **Validation “latest” views** | `v_latest_validation` and `v_latest_validation_run` both use `DISTINCT ON (extract_run_id) … ORDER BY extract_run_id, created_at DESC` on `case_validation_runs`. | They are **one row per extract run**, not per `case_id`. Today the two view definitions are **identical**; consumers should not assume different semantics until the views diverge in a future migration. |
| **Validation cardinality** | `UNIQUE (extract_run_id)` on `case_validation_runs` — at most **one** validation row per extraction run. | Do not design for multiple validation rows per same `extract_run_id` without dropping that constraint. |
| **Decision idempotency** | Partial unique index on `case_decision_runs (case_id, extract_run_id) WHERE extract_run_id IS NOT NULL`. | Re-runs for the same extract are deduped at the DB layer when `extract_run_id` is set. |
| **`cases` lifecycle** | Table has both `status` (CHECK: draft → … → completed) and `case_status` (text, default `DRAFT`, no CHECK in snapshot). Also legacy AI mirrors: `eligibility_status`, `strength_score`, `strength_score_value` on `cases` — treat as **legacy / UI convenience**; versioned inference lives in `case_decision_runs`. | Do not describe a single `case_status` enum as the only workflow field; align product copy with `status` vs `case_status` intentionally or deprecate one path. |
| **`regulatory_clauses`** | Columns: `id`, `document_id`, `clause_ref`, `clause_type`, `title`, `text_content`, `source_ref`, `created_at`, `embedding`. | Richer normative models (e.g. `conditions` / `exceptions` jsonb, `applies_to`, date ranges) are **roadmap** unless added by a later migration. |
| **`case_document_verifications`** | Base column is `decision` (not `verification_decision`). The view `case_documents_enriched` exposes it as `verification_decision`. | Edge code and SQL must use the correct name per layer. |
| **`case_document_extractions`** | `validation_status` defaults to **`unreviewed`**, not “unvalidated”. | Align UX and docs with the default. |
| **`run_validation_v1`** | Inserts `source = 'rules'` (not `model`) for the rule-based path in the current function body. | CHECK on `source` allows `model`, `rules`, `hybrid`. |

---

## 2. Core data layer (tables & views)

The subsections below **amplify** the per-table wiki pages with governance and pipeline context. For raw column lists, prefer the migration file or the individual `*-table` wiki pages.

### 2.1 `cases`

**Purpose:** Canonical container for one victim dispute; stable `id` across intake, documents, extracts, decisions, reports.

**Deployed highlights:** `case_key`, `user_id`, `creator_user_id`, `owner_user_id`, `claim_type` (CHECK), `jurisdiction`, `claim_amount` / `claim_currency`, `institution_name`, `incident_date` / `incident_datetime`, `dispute_category`, `primary_narrative`, `router_session_id`, privacy fields, `status` + `case_status`, legacy `eligibility_status` / `strength_score` / `strength_score_value`.

**Principle:** Keep `cases` relatively conservative; versioned evaluative outputs belong in **run tables** and JSON artefacts.

### 2.2 `case_intake`

**Purpose:** Append-friendly, versioned **raw user testimony** (`answers_json`, `narrative_text`) with provenance (`source`, `intake_type`, `language`, `timezone`, `is_user_confirmed`). `version` is auto-assigned when null via trigger `set_case_intake_version`.

**Separation:** Not for derived narratives or model decisions — see `case_narratives` and `case_extract_runs`.

### 2.3 `case_narratives`

**Purpose:** Derived narratives (tier-0 summaries, timelines, reports) for reasoning, embeddings, and UX — **not** primary evidence.

**Traceability:** `intake_id`, `extract_run_id`, `decision_run_id` link back to upstream artefacts. Treat as **append-oriented** in product design (Tier-0 edge path may upsert specific `(case_id, narrative_type, source_ref)` — see [[tier‐0 narrative generator]] and enforce uniqueness if you need hard idempotency).

### 2.4 `case_events`

**Purpose:** Append-only **timeline ledger** (not “current state”). `event_time` vs `created_at`; optional `confidence` for inferred events (standardise 0–1 in application copy).

**Gap:** No `payload_json` today — complex payloads must live in `description`, linked tables, or a future migration.

### 2.5 `case_extract_runs`

**Purpose:** Immutable structured snapshot from intake/narratives: `extract_json`, `missing_fields`, `model_name`, `prompt_version`, optional `intake_id`.

**Pipeline rule:** Decisioning should consume extracts (and document extractions), not raw intake alone — see [[run case extract v3]] / v1 paths in repo.

### 2.6 `case_validation_runs` & validation views

**Purpose:** Quality checkpoint before / alongside decisioning: `missing_fields`, `ambiguities`, `questions_to_user`, `validation_summary`, `status` (`created` \| `valid` \| `needs_user` \| `invalid` \| `error`), `source` (`model` \| `rules` \| `hybrid`), provenance + `raw_output` (PII-sensitive).

**Views:** `v_latest_validation` / `v_latest_validation_run` return the latest row **per `extract_run_id`** — use when you care about the validation attached to a **specific extraction**. For “validation for whatever extract the latest decision used”, follow the same lineage as `get_case_eligibility` / `run_report_selfserve_v1` (latest decision → its `extract_run_id` → validation row for that id).

### 2.7 Regulatory corpus

- **`regulatory_documents`** — Jurisdiction-scoped sources; `full_text` as `tsvector`; `embedding` for RAG; summarised duty fields are interpretive aids, not substitutes for full text.
- **`regulatory_clauses`** — **Clause-level** units in the **slim** schema above; `match_regulatory_clauses` / `match_regulatory_clauses_threshold` (see §3) power retrieval.

### 2.8 `public_decisions` & `decision_sources_inbox`

**`public_decisions`:** Canonical **external** published decisions; rich JSON fields (`issues_findings`, `signals`, `decision_terms`, `timeline`, etc.); **not** written by the live user-case outcome path.

**`decision_sources_inbox`:** Staging queue for discovered URLs before ingest into `public_decisions`. Operational statuses are convention-driven (`new` default in DB); align with [[decision url inbox]] edge function.

### 2.9 Document pipeline (`case_documents` → `case_documents_content` → `case_document_chunks` → extractions / verifications → `case_documents_enriched`)

**Chain of custody:** File metadata on `case_documents`; versioned parse output on `case_documents_content` (`content_sha256`, `pipeline_version`); deterministic chunks on `case_document_chunks` with **`UNIQUE (content_id, chunk_index)`**; structured facts + `citations` on `case_document_extractions`; type verification audit on `case_document_verifications`.

**`case_documents_enriched`:** Joins extractions to verifications on `(document_id, content_id)` — primary read surface for [[run case decision v1]] document signals.

### 2.10 `case_decision_runs`

**Purpose:** Append-oriented **decision ledger** per case. `decision_json` must satisfy CHECKs when `decision_version` is `case_decision_v1` (includes `eligibility` + `references` with score/status). `extract_run_id` / `validation_run_id` bind provenance.

**Read path:** `get_latest_decision_run(p_case_id)` returns the latest row by `created_at DESC` (handle ties in application if needed).

### 2.11 `case_outcomes`

Ground-truth **post-resolution** labels (`outcome_type` CHECK). **Not** fed into live eligibility — avoids leakage and feedback loops.

### 2.12 `case_entitlements` vs `user_entitlements`

- **`case_entitlements`** — Per-case plan (`free` \| `self_serve_report` \| `escalation_pack`) + `features` JSON; used with `get_effective_entitlement(case_id)` for **case-scoped** gating.
- **`user_entitlements`** — Per-user plan/features; default row created by auth trigger `handle_new_user_entitlement`.

**`get_case_eligibility(case_id)`** (newer migration) composes effective entitlements, prerequisite flags (extract, validation, decision, documents), and **`eligible_actions`** so self-serve report flow cannot drift from `run_report_selfserve_v1` lineage.

### 2.13 `reports`

Artifact store: `report_type`, `status` (CHECK: `DRAFT` \| `COMPLETED` \| …), `report_json`, `source_decision_run_id`, `inputs_hash` for dedupe. **PII / RLS:** treat `report_json` as highly sensitive.

### 2.14 Other notable tables (brief)

- **`profiles`** + **`handle_new_user`** — Auth sync; role coercion and notification defaults (see migration).
- **`case_responses`**, **`case_collaborators`**, **`router_sessions`**, **`evidence`** (legacy-style evidence), **`llm_runs`** — Support collaboration, pre-case routing, observability; not all are on every pipeline diagram.

---

## 3. Database functions (Postgres)

| Function | Role |
|----------|------|
| `get_latest_decision_run(p_case_id uuid)` | Returns latest `case_decision_runs` row for UI / orchestration. |
| `get_effective_entitlement(p_case_id uuid)` | JSON effective plan/features for a case. |
| `get_case_eligibility(p_case_id uuid)` | **SECURITY DEFINER** eligibility JSON for gating (self-serve vs decision vs escalation); aligns resolved ids with report flow. |
| `match_public_decisions` / `match_public_decisions_threshold` | pgvector precedent retrieval over `public_decisions.embedding`. |
| `match_regulatory_clauses` | **Overloaded:** (embedding, match_count) uses `<->` ranking; (embedding, match_count, threshold) and `match_regulatory_clauses_threshold` add threshold filtering — confirm which signature edge functions call. |
| `run_validation_v1(p_extract_run_id uuid)` | Rule-based validation insert; returns new validation id. |
| `set_case_intake_version` | BEFORE INSERT trigger helper for monotonic `version`. |
| `set_updated_at` | Generic `updated_at` touch trigger. |

---

## 4. Edge functions (index)

Detailed HTTP contracts live on each page; architecturally:

| Area | Functions |
|------|-----------|
| Intake / extract | [[run case extract v3]], `run_case_extract_v1` (repo) |
| Validation | Rules in DB `run_validation_v1`; model validation may appear in other paths |
| Decision | [[run case decision v1]] — evidence ranking, RPC retrieval, strict JSON, score/status enforcement |
| Reports | [[run report selfserve v1]] — simulation key, scrub pipeline, `reports` persistence |
| Tier-0 | [[tier‐0 narrative generator]] |
| Documents | **gemini-task** (parse → verify → chunk → extract) — see repo `supabase/functions` |
| Embeddings worker | [[backfill embeddings v1]] |
| Decision URL queue | [[decision url inbox]] |

---

## 5. Audit patterns (summary)

- **Append-only runs** for extract, validation, decision, document parse/extract/verify.
- **Views** for “latest” projections — understand **grain** (`case_id` vs `extract_run_id`).
- **Ground-truth isolation** — `case_outcomes` / `public_decisions` vs live `case_decision_runs`.
- **Human overrides** — newer `case_intake` rows and explicit answers supersede older model extractions when orchestration respects them.

---

## 6. Changelog (doc maintenance)

| Date | Change |
|------|--------|
| 2026-04-19 | Initial consolidated reference; corrected validation view grain and `regulatory_clauses` slim schema vs roadmap. |
