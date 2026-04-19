# Frontend integration handover (April 16, 2026)

Notes from the **AI Start Up catch-up** walkthrough (Masha → Elena): what the frontend should call, which Supabase tables to read/write, and how that maps to the checked-in schema and Edge Functions.

**Recording (Fathom):** [Meeting recording](https://fathom.video/share/KkxEZBoYQNK1VtHNzMoaQ5kNYG1WnL5f)

**Schema source of truth:** `supabase/migrations/` in the PROD repo — especially `20260314055326_remote_schema.sql` and RPC additions such as `get_case_eligibility`. Narrative below is **aligned to that**; where the transcript used informal names, the mapping table resolves them.

---

## Transcript ↔ production names

| Transcript / informal | What to use in code / Supabase |
|------------------------|---------------------------------|
| `runCaseExtract` | Edge Function **`run_case_extract_v3`** (`supabase/functions/run_case_extract_v3`). Request body: `{ "case_id": "<uuid>" }` (POST). The repo also contains `run_case_extract_v1`, v2, v4 — **standardise on v3** unless a ticket explicitly points elsewhere. |
| `force_true` (avoid redundant processing) | **`run_case_extract_v3` does not take a `force` flag** in the current handler; each successful call **inserts a new** `case_extract_runs` row. For **documents**, **`evidence_processed_v2`** accepts `"force": true` to re-run Gemini when a content row already exists for the same model/prompt/pipeline version. |
| “Evidence Processed” | Edge Function **`evidence_processed_v2`** — body: `{ "document_id": "..." }` **or** `{ "case_id": "...", "force"?: boolean, "max_docs"?: number, "reprocess_errors_only"?: boolean, "continue_on_error"?: boolean }`. There is also **`gemini-task`** for a narrower per-document parse/classify path; avoid calling both on the same doc without a product rule. |
| “T‑zero narrative generator” | Edge Function folder **`bright-function`** in the repo (see wiki [[tier‐0 narrative generator]]). Writes `case_narratives` rows: `tier0_summary`, `tier0_evidence_checklist`, and when valid, **`tier0_srf_signal`**. |
| “Run Report Self‑Serve” | Edge Function **`run_report_selfserve_v1`**. Today it is gated with a **`simulation_key`** body field vs env `SIMULATION_KEY` (no JWT) — treat as **MVP / simulation** until you wire auth. Server uses **`get_case_eligibility(p_case_id)`** so gating cannot drift from prerequisites. |
| “User tier free / paid” | **Two layers:** `user_entitlements` (per user, default `plan = free` via trigger `handle_new_user_entitlement`) and optional **`case_entitlements`** (per-case upgrade). Effective gates come from **`get_effective_entitlement(case_id)`** → merged `plan` + `features.*`. Plan values in DB are constrained to **`free` \| `self_serve_report` \| `escalation_pack`** — map product language “Tier 1 / paid self‑serve” → **`self_serve_report`**. |
| “Display extracted_json” | Read **`case_document_extractions.extracted_json`** (and/or **`case_documents_enriched`** for a joined read model). Denormalised doc status: **`case_documents.verification_status`**, **`verification_confidence`**, **`verified_document_type`**. |

---

## 1. Core loop: narrative → extract → gap questions

**Intent (transcript):** Turn free text into structured JSON; **nulls** (and explicit missing lists) drive follow‑up questions; user answers feed the next extract.

**Supabase-aligned flow**

1. **Capture narrative**
   - Persist user / voice transcript text on **`cases.primary_narrative`** when that is the canonical “headline” story field.
   - Also capture structured / iterative answers in **`case_intake`** (`narrative_text`, `answers_json`, `version`, `is_user_confirmed`, …) so you preserve **what the user actually said** over time.

2. **Run extraction**
   - Invoke **`run_case_extract_v3`** with `{ case_id }`.
   - Read the newest row from **`case_extract_runs`**: **`extract_json`** (structured facts) and **`missing_fields`** (array of gaps the server computed).

3. **Drive the questionnaire**
   - **Parse `extract_json`** for `null` / missing nested fields (e.g. timeline / institution / loss paths — exact shape is versioned in the extract schema).
   - **Merge** with **`missing_fields`** and, when you run rules validation, **`case_validation_runs.questions_to_user`** / **`missing_fields`** from **`run_validation_v1`** (SQL function) for machine-generated question objects.
   - Present **specific** questions per gap (transcript: incident date, bank name, etc. — map to your schema paths).

4. **Iterate**
   - Save answers as a **new** `case_intake` row (higher `version`) or extend `answers_json` per product rules.
   - Call **`run_case_extract_v3`** again → new `case_extract_runs` row. Compare history if you need “what we knew at time T”.

**Fathom deep link (transcription + primary narrative):** [~4:14](https://fathom.video/share/KkxEZBoYQNK1VtHNzMoaQ5kNYG1WnL5f?timestamp=253.9999)

---

## 2. Document processing: upload → classify → show status

**Intent:** After upload, show classification, confidence, and accepted / rejected / needs review; prompt re‑upload when appropriate.

**Supabase-aligned flow**

1. **Upload** creates **`case_documents`** (storage pointer + user-declared `document_type`) and stores the blob in Supabase Storage.

2. **Process** with **`evidence_processed_v2`** (`document_id` or batch by `case_id`).

3. **Read back for UI**
   - **`case_documents`**: `processing_status`, `processing_error`, **`verification_status`** (`accepted` \| `rejected` \| `needs_review` in current verifier), **`verification_confidence`**, `verified_document_type`.
   - **`case_document_extractions`**: **`extracted_json`**, `extracted_text`, `confidence`, `extraction_type`, `schema_version`.
   - Optional single query: view **`case_documents_enriched`**.

**Plain-text / `.txt` uploads:** The worker’s MIME sniff defaults unknown types toward **`image/jpeg`** for Gemini inline data — **plain `.txt` is not first-class** today; prefer PDF/image or extend MIME detection before promising `.txt` support.

**Fathom deep link (evidence early in flow):** [~21:03](https://fathom.video/share/KkxEZBoYQNK1VtHNzMoaQ5kNYG1WnL5f?timestamp=1262.9999)

---

## 3. Tier‑0 (freemium): summary + checklist + SRF signal

**Trigger:** invoke **`bright-function`** (same contract as [[tier‐0 narrative generator]] wiki page).

**Outputs (in `case_narratives`):**

| `narrative_type` | UX block |
|------------------|----------|
| `tier0_summary` | Short chronological incident summary |
| `tier0_evidence_checklist` | Recommended evidence to gather |
| `tier0_srf_signal` | **Preliminary, non-binding** Singapore **SRF / telco path** signal text (when the model returns valid `srf_signals`) |

**Frontend:** compose the three blocks into one friendly screen; label the SRF block as **informational only** (not a final eligibility decision — that lives in **`case_decision_runs`** for paid decisioning flows).

---

## 4. Run Report Self‑Serve (paid tier)

**Trigger:** **`run_report_selfserve_v1`** after prerequisites exist (latest decision + extract lineage — see RPC `get_case_eligibility`).

**Access control (transcript → schema):**

- On registration, rely on **`user_entitlements`** default (`plan = free`) created by **`handle_new_user_entitlement`**.
- On Stripe success, update **`user_entitlements.plan`** and/or merge **`features`** JSON (e.g. `allow_self_serve_report`) — exact keys should match what **`get_effective_entitlement`** expects (see migration SQL).
- **Per-case upgrade:** insert/update **`case_entitlements`** with `plan = 'self_serve_report'` (and optional `expires_at`) so a single case can be paid while the user stays free elsewhere.

**Gate before showing “Generate report”:**

- Call **`supabase.rpc('get_case_eligibility', { p_case_id })`**.
- Require **`eligible_actions.run_report_selfserve === true`** (and/or `features.self_serve_report`) — do **not** invent parallel tier checks client-side only.

**Current MVP caveat:** `run_report_selfserve_v1` still expects **`simulation_key`** in the body for non-JWT simulation — remove/replace when you attach real auth.

**Fathom deep link (entitlements / Stripe):** [~47:50](https://fathom.video/share/KkxEZBoYQNK1VtHNzMoaQ5kNYG1WnL5f?timestamp=2869.9999)

---

## 5. Regulatory frameworks (ABS / UPG / SRF)

**Product intent:** Analysis should be grounded in **ABS** (Australian Banking Code style practice), **UPG** (unauthorised payment / protected-account style framing), and **SRF** (Singapore shared responsibility / scam-assisted flows).

**Schema reality:** There is **no separate ABS table**. Authoritative text and clause units live in **`regulatory_documents`** and **`regulatory_clauses`**, with **`embedding`** populated (e.g. via [[backfill embeddings v1]]) so **`match_regulatory_clauses`** / **`match_regulatory_clauses_threshold`** can retrieve context for decisioning.

**Action:** ingest ABS / other corpora into those tables + embeddings — same pipeline as other regulators.

---

## 6. UX polish from the session

Add **grey placeholder prompts** on the first narrative field to improve first-pass data quality (jurisdiction, dates, amounts, what the user clicked/shared).

**Fathom deep link:** [~32:58](https://fathom.video/share/KkxEZBoYQNK1VtHNzMoaQ5kNYG1WnL5f?timestamp=1977.9999)

---

## 7. Ownership checklist (verbatim action items)

| Owner | Item |
|-------|------|
| **Elena (frontend)** | Transcription + save to **`cases.primary_narrative`**; call **`run_case_extract_v3`**; parse gaps; prompt; re-run extract loop. |
| **Elena** | Move evidence upload early; call **`evidence_processed_v2`**; show **`extracted_json` / verification**; prompt re-upload when rejected. |
| **Elena** | Intake guidance (grey prompts) on initial input. |
| **Elena** | Implement entitlements: default free; Stripe → **`self_serve_report`** (and/or `features`); gate **`run_report_selfserve_v1`** using **`get_case_eligibility`**. |
| **Elena** | Call **`bright-function`** for freemium tier‑0; call **`run_report_selfserve_v1`** only when eligible. |
| **Maria** | Upload ABS (and related) documents into **`regulatory_documents`** / **`regulatory_clauses`** + embeddings. |
| **Maria** | Clean up legacy Edge Function versions in the repo / Supabase dashboard once the frontend is pinned to v3 + `evidence_processed_v2`. |

---

## See also

- [[GuideBuoy Data Schema Reference]] — audit principles, view grains, table roles.
- [[Data Model Overview]] — entity index.
- [[run case extract v3]], [[run report selfserve v1]], [[tier‐0 narrative generator]], [[backfill embeddings v1]], [[evidence_processed_v2]].
