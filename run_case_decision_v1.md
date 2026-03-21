# Edge Function - `run_case_decision_v1`

## Purpose

`run_case_decision_v1` generates a structured case decision from the latest case extraction, enriched document evidence, retrieved regulatory clauses, and retrieved public decisions.

It is designed to:

- read the latest `case_extract_runs` record for a case
- reuse an existing decision when the same `(case_id, extract_run_id)` has already been processed
- rank enriched document evidence and prefer stronger evidence sources
- embed normalized case facts and evidence snippets for retrieval
- retrieve relevant regulatory clauses and public decisions
- ask OpenAI to produce a strict JSON decision
- enforce server-side invariants on score, status, gaps, and references
- write the final decision into `case_decision_runs`

This function is an internal backend decisioning workflow. It is not a frontend user-facing function.

---

## Function Type

Backend decisioning and retrieval function  
Internal processing workflow  
Not user-facing

---

## Trigger Method

**POST only**

The function rejects all non-POST requests with HTTP `405`.

---

## Request Body Example

```json
{
  "case_id": "uuid",
  "force": false,
  "top_k_clauses": 10,
  "top_k_decisions": 10,
  "clause_similarity_threshold": 0.12,
  "prompt_version": "decision_v1.2_spans_doc_types"
}
```

---

## Inputs

### Fields

#### `case_id` (required)

The case to evaluate.

#### `force` (optional)

Controls idempotent reuse behavior.

- `false` -> if a decision already exists for the same `(case_id, extract_run_id)`, return the existing decision
- `true` -> if a decision already exists for the same `(case_id, extract_run_id)`, update it with a newly generated decision

#### `top_k_clauses` (optional)

Number of regulatory clause matches to retrieve.

- Default: `10`
- Allowed range: `1-20`

#### `top_k_decisions` (optional)

Number of public decision matches to retrieve.

- Default: `10`
- Allowed range: `1-20`

#### `clause_similarity_threshold` (optional)

Similarity threshold for clause retrieval.

- Default: `0.12`
- Allowed range: `0-1`

#### `prompt_version` (optional)

Label stored with the decision run.

- Default: `decision_v1.2_spans_doc_types`

---

## Environment Variables

### Required

- `SUPABASE_URL`
- `SUPABASE_SERVICE_ROLE_KEY`
- `GuideBuoy_EdgeFunction`

### Optional

- `CASE_DECISION_MODEL`

Default model if not provided:

- `gpt-4.1-mini`

---

## Idempotency Behavior

The function uses the combination of:

- `case_id`
- `extract_run_id`

as the effective decision idempotency key.

Behavior:

- if an existing `case_decision_runs` row exists and `force = false`, the function returns that row unchanged
- if an existing row exists and `force = true`, the function updates that row
- if no existing row exists, the function inserts a new row

This supports repeat-safe operation for the latest extraction state.

---

## High-Level Flow

1. Validate required environment variables
2. Reject non-POST requests
3. Parse the request body
4. Validate `case_id`
5. Load the latest `case_extract_runs` row for the case
6. Check whether a decision already exists for `(case_id, extract_run_id)`
7. Reuse the existing decision if allowed
8. Load enriched document evidence from `case_documents_enriched`
9. Rank evidence and build evidence snippets
10. Normalize core case facts from `extract_json`
11. Build retrieval text from facts and evidence
12. Generate an embedding using OpenAI
13. Retrieve regulatory clauses by vector similarity
14. Retrieve public decisions by vector similarity
15. Infer server-side gaps only from null or undefined fields
16. Compute server-side score guidance
17. Call OpenAI Responses API using a locked JSON schema
18. Enforce server-side invariants on the returned decision
19. Insert or update `case_decision_runs`
20. Return the decision together with retrieval and scoring debug data

---

## Locked Decision Schema

The function requires the model to output JSON matching a locked schema named:

- `case_decision_v1`

The schema version stored in the output is:

- `decision_version = "case_decision_v1"`

### Required Top-Level Fields

- `decision_version`
- `case_id`
- `generated_at`
- `summary`
- `eligibility`
- `critical_flags`
- `gaps`
- `recommended_actions`
- `references`
- `diagnostics`

### Eligibility Structure

`eligibility` includes:

- `status` -> `low`, `medium`, or `high`
- `score` -> integer from `0` to `100`
- `rationale`

### Critical Flags

Each item includes:

- `code`
- `severity` -> `info`, `warning`, or `critical`
- `title`
- `detail`
- `evidence_refs`

### Gaps

Each gap includes:

- `field`
- `question`
- `why_needed`
- `priority` -> `p0`, `p1`, or `p2`
- `expected_type`
- `allowed_values`
- `example_answer`

### Recommended Actions

Each action includes:

- `action`
- `why`
- `priority`
- `depends_on_gaps`
- `reference_refs`

### References

`references` contains:

- `regulatory_clauses`
- `public_decisions`
- `evidence`

### Diagnostics

`diagnostics` contains:

- `assumptions`
- `limits`

---

## What It Reads

### `case_extract_runs`

The function loads the latest extraction run for the case:

- `id`
- `case_id`
- `extract_json`
- `missing_fields`
- `created_at`

If no extract run exists, the function returns HTTP `404`.

### `case_decision_runs`

The function checks for an existing row using:

- `case_id`
- `extract_run_id`

### `case_documents_enriched`

The function reads enriched evidence rows, including:

- `extraction_id`
- `case_id`
- `document_id`
- `content_id`
- `extracted_text`
- `extracted_json`
- `extraction_confidence`
- `extraction_created_at`
- `declared_document_type`
- `predicted_document_type`
- `verification_confidence`
- `verification_decision`
- `verification_reason`
- `verification_spans`
- `verified_at`

### Retrieval RPCs

The function calls:

- `match_regulatory_clauses_threshold(query_embedding, match_count, similarity_threshold)`
- `match_public_decisions(query_embedding, match_count)`

The clause retrieval RPC uses an explicit threshold. The public decisions RPC does not accept a threshold parameter in this function.

---

## What It Writes

### `case_decision_runs`

The function inserts or updates a row with:

- `case_id`
- `extract_run_id`
- `decision_json`
- `eligibility_status`
- `strength_score_value`
- `model_name`
- `prompt_version`
- `created_at` on insert

---

## Evidence Selection Strategy

The function builds decision evidence from:

- the latest case extraction JSON
- top-ranked enriched document evidence

### Ranking Preferences

Evidence ranking prefers:

- `CYBER_REPORT` document type
- content mentioning cyber, forensic, expert, or malware terms
- content suggesting no credentials or no OTP sharing
- content mentioning unauthorised activity
- verified documents
- documents with evidence spans

### Useful Content Rule

A document is considered useful if it has either:

- one or more evidence spans, or
- at least about `80` characters of extracted text

### Spans-First Evidence

For each selected document, the function prefers:

1. `verification_spans`
2. `extracted_json.evidence_spans`
3. fallback to `extracted_text`

This means page-aware quoted spans are preferred over raw text.

### Evidence Source Types

The final evidence array can include:

- `case_extract_run`
- `case_document_extraction`

---

## Normalized Facts

The function extracts normalized facts from `extract_json`, including:

### Case Metadata

- `jurisdiction`
- `institution_name`
- `claim_type`
- `claim_amount`
- `claim_currency`

### Timeline

- `incident_at`
- `reported_to_institution_at`
- `reported_to_police_at`

### Customer Actions

- `shared_otp`
- `provided_credentials`
- `clicked_phishing_link`
- `approved_push_notification`
- `installed_remote_access_software`

### Institution Actions

- `payee_added`
- `limits_changed`
- `step_up_authentication_used`
- `transaction_block_attempted`

### Evidence Confidence

- `evidence_status.confidence`

These facts are used both for retrieval and for score guidance.

---

## Retrieval Pipeline

The function converts normalized facts and evidence snippets into a retrieval text block.

### Embedding Model

Uses:

- `text-embedding-3-small`

### Regulatory Clause Retrieval

Calls:

- `match_regulatory_clauses_threshold`

Parameters:

- `query_embedding`
- `match_count`
- `similarity_threshold`

### Public Decision Retrieval

Calls:

- `match_public_decisions`

Parameters:

- `query_embedding`
- `match_count`

### Retrieval Payload

The model input includes:

- normalized facts
- full `extract_json`
- evidence snippets
- server-inferred gaps
- scoring guidance
- retrieved regulatory clause candidates
- retrieved public decision candidates
- constraints for gap creation

---

## Gap Inference Rules

The function generates server-side gaps only when fields are:

- `null`, or
- `undefined`

It never creates gaps for fields that are explicitly `false`.

### Candidate Gap Paths

The built-in inferred gaps target fields such as:

- `customer_actions.clicked_phishing_link`
- `customer_actions.provided_credentials`
- `customer_actions.approved_push_notification`
- `customer_actions.installed_remote_access_software`
- `institution_actions.limits_changed`

Each inferred gap includes:

- a user-facing question
- why the value is needed
- priority
- expected type
- allowed values
- example answer

---

## Score Guidance Rules

The function computes server-side scoring guidance before calling the model.

It examines:

- evidence confidence
- whether the customer appears to have taken no risky authorising actions
- whether institutional control facts remain unknown

### No-Customer-Fault Rule

`no_customer_fault` becomes true only when all of these are explicitly `false`:

- `shared_otp`
- `provided_credentials`
- `clicked_phishing_link`
- `approved_push_notification`
- `installed_remote_access_software`

### Suggested Score Rules

Default suggested score starts at `50`.

It increases under stronger evidence conditions, for example:

- `75` when confidence is high and there is no customer fault
- `85` when confidence is high, there is no customer fault, and the institution-side gap is not the only remaining issue

The function also computes a `suggested_min_score`.

If confidence is high and there is no customer fault, the model should not go below that minimum without citing contradictory evidence.

---

## OpenAI Decision Generation

The function calls the OpenAI Responses API and requests strict JSON schema output.

### Model Prompt Rules

The system instructions require the model to:

- output strict JSON matching the supplied schema
- avoid inventing facts
- use only provided inputs
- create gaps only for null, unknown, or missing values
- avoid creating gaps for explicit true or false values
- avoid negative claims unless supported by evidence quotes
- cite only retrieved candidates that were actually provided
- set unavailable candidate fields to `null`
- treat cross-jurisdiction public decisions as weaker guidance when relevant

### Output Format

The API call uses:

- `text.format.type = "json_schema"`
- schema name: `case_decision_v1`

---

## Server-Side Invariants

After the model returns a decision, the function enforces several invariants.

### Fixed Fields

The function overwrites:

- `decision_version`
- `case_id`
- `generated_at`

### Gap Merge

The function merges:

- model-generated gaps
- server-inferred gaps

Deduplication is performed by `field`.

### Required Containers

The function ensures these exist and are arrays or objects as expected:

- `critical_flags`
- `recommended_actions`
- `references`
- `references.regulatory_clauses`
- `references.public_decisions`
- `references.evidence`
- `diagnostics`
- `diagnostics.assumptions`
- `diagnostics.limits`

### Evidence Injection

If the model returns an empty `references.evidence`, the function injects the server-built evidence list and records that in diagnostics.

### Score Clamp

The function makes the server authoritative for the final score:

- converts the score to an integer
- clamps the value to `0-100`

### Score Floor

If the model score is below the server `suggested_min_score`, the function raises the score to the minimum and records that adjustment in diagnostics.

### Status Derivation

The function forces `eligibility.status` to match the final score:

- `low` for score less than `40`
- `medium` for score from `40` to `84`
- `high` for score `85` or above

### Language Cleanup

The function also rewrites contradictory wording in:

- `summary`
- `eligibility.rationale`

For example, if the final status is `medium`, it normalizes phrases like:

- `high eligibility` -> `moderate to strong eligibility`
- `assessed as high` -> `assessed as medium`

---

## Database Columns Derived from Decision

The function stores these DB-level decision fields separately from `decision_json`:

- `eligibility_status`
- `strength_score_value`

These are always derived from the final server-authoritative score and status.

---

## Response Behavior

### Reused Existing Decision

When a matching decision already exists and `force = false`, the function returns:

- `ok: true`
- `reused: true`
- existing `decision_run_id`
- `case_id`
- `extract_run_id`
- `eligibility_status`
- `strength_score_value`
- `decision_json`

### Newly Generated or Updated Decision

When the function generates a new decision or updates an existing one, it returns:

- `ok: true`
- `reused: false`
- `updated_existing`
- `decision_run_id`
- `case_id`
- `extract_run_id`
- `eligibility_status`
- `strength_score_value`
- `decision_json`
- `debug`

### Debug Payload

The debug block includes:

- `clause_threshold`
- retrieved clause count
- retrieved decision count
- top clause similarity values
- top decision similarity values
- evidence document extraction IDs used
- top ranked document types and confidences
- scoring guidance

### Fatal Errors

On errors, the function returns plain text with HTTP `500`.

The error text includes:

- error name
- message
- stack trace where available

---

## Why It Exists

Without this function:

- case extraction remains disconnected from precedent and regulatory retrieval
- evidence ranking is not standardized
- decision outputs may be inconsistent across repeated runs
- gaps may be over-generated for explicit false values
- score and status may drift apart
- database decision fields may not match JSON decision content

With this function:

- the latest extraction is converted into a structured decision record
- retrieval is grounded in vector similarity over facts and evidence
- evidence spans are preferred over weaker raw text
- gaps are restricted to truly missing values
- score, status, and wording are kept internally consistent
- decisions can be safely reused or force-refreshed

---

## Tier / Access

**Internal only**

This function should not be exposed directly to end users.

It uses:

- service-role Supabase access
- internal extraction and enriched document views
- retrieval RPCs
- OpenAI embeddings and decision generation

It is best suited for:

- backend orchestration
- controlled internal workflows
- admin-triggered processing
- case pipeline decision stages

---

## Dependencies

- Supabase Edge Functions
- `@supabase/supabase-js`
- OpenAI Embeddings API
- OpenAI Responses API
- `case_extract_runs`
- `case_decision_runs`
- `case_documents_enriched`
- `match_regulatory_clauses_threshold`
- `match_public_decisions`

---

## Risks

- reusing only the latest extract run may hide older but still relevant extraction history
- evidence ranking heuristics may overweight specific document types such as cyber reports
- public decision retrieval has no threshold in this function, so weaker matches may still be included
- score floor logic can override the model's lower score when the server rule applies
- wording normalization may flatten nuance in the model narrative
- empty or low-quality extracted evidence reduces retrieval quality
- fatal errors return plain text rather than structured error JSON
- cross-jurisdiction precedents may still be over-read if relevance text is weak

---

## Suggested Improvements

- add explicit auth guardrails for invocation
- add structured JSON error responses
- persist retrieval candidates and final evidence mapping separately for auditability
- track model cost and token usage
- store retrieval embedding metadata for observability
- add thresholding or post-filtering for public decision matches
- expand scoring guidance rules beyond the current no-customer-fault pattern
- add richer provenance between references and exact evidence items used
- add request-level tracing or run-stage markers similar to extraction workflows

---

## Current Hard-Coded Defaults

- decision schema version: `case_decision_v1`
- embedding model: `text-embedding-3-small`
- default decision model: `gpt-4.1-mini`
- default prompt version: `decision_v1.2_spans_doc_types`
- default `top_k_clauses`: `10`
- default `top_k_decisions`: `10`
- default `clause_similarity_threshold`: `0.12`
- maximum selected evidence documents: `6`
- maximum evidence items built per selected document: `6`

---

## Example Success Response

```json
{
  "ok": true,
  "reused": false,
  "updated_existing": false,
  "decision_run_id": "uuid",
  "case_id": "uuid",
  "extract_run_id": "uuid",
  "eligibility_status": "medium",
  "strength_score_value": 75,
  "decision_json": {
    "decision_version": "case_decision_v1",
    "case_id": "uuid",
    "generated_at": "2026-03-21T00:00:00.000Z",
    "summary": "The case shows moderate to strong eligibility based on the extracted evidence and retrieved guidance.",
    "eligibility": {
      "status": "medium",
      "score": 75,
      "rationale": "The available evidence supports a medium-strength case, subject to the documented limits and remaining gaps."
    },
    "critical_flags": [],
    "gaps": [],
    "recommended_actions": [],
    "references": {
      "regulatory_clauses": [],
      "public_decisions": [],
      "evidence": []
    },
    "diagnostics": {
      "assumptions": [],
      "limits": []
    }
  },
  "debug": {
    "clause_threshold": 0.12,
    "retrieved_clause_count": 10,
    "retrieved_decision_count": 10,
    "top_clause_similarity": [0.71, 0.69],
    "top_decision_similarity": [0.65, 0.62]
  }
}
```
