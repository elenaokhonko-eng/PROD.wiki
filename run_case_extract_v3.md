# Edge Function - `run_case_extract_v3`

## Purpose

`run_case_extract_v3` builds a structured case extraction from case data, intake data, narratives, and document-derived evidence.

It is designed to:

- assemble a single extraction payload for a case
- compute key facts from evidence before model inference
- send a curated evidence digest to OpenAI in strict JSON mode
- enforce server-computed values back into the extraction result
- write the extraction run to the database
- optionally trigger validation through `run_validation_v1`

This function is an internal backend workflow in the case-processing pipeline. It is not a frontend user-facing function.

---

## Function Type

Backend extraction and orchestration function  
Internal processing workflow  
Not user-facing

---

## Trigger Method

### `GET`

Used as a healthcheck.

Returns:

- `ok`
- `version`
- `request_id`

### `POST`

Runs the extraction workflow.

---

## Version

Current hard-coded version string:

```text
run_case_extract_v3::v2.1.3::two-tier-evidence+loss-keyword-override+txn-dedupe-filter+reporting-dates(first-report+type-aware)::atomic-rpc+stages
```

The embedded change notes indicate that this version includes:

- first-report prioritisation for institution reporting dates
- type-aware evidence preference
- two-tier evidence handling
- transaction deduplication and filtering
- loss override logic
- atomic validation RPC handling
- diagnostic stage markers

---

## Inputs

### Request Body Example

```json
{
  "case_id": "uuid",
  "skip_validation": false
}
```

### Fields

#### `case_id` (required)

The case to extract.

#### `skip_validation` (optional)

- `false` -> run extraction and then call `run_validation_v1`
- `true` -> run extraction only and skip validation

---

## Environment Variables

### Required

- `SUPABASE_URL`
- `SUPABASE_SERVICE_ROLE_KEY`
- `GuideBuoy_EdgeFunction`

### Optional

- `CASE_EXTRACT_MODEL`

Default model if not provided:

- `gpt-4.1-mini`

---

## High-Level Flow

1. Validate environment variables
2. Accept `GET` healthcheck or `POST` extraction request
3. Parse request body
4. Load the case
5. Load latest intake row
6. Load latest narrative row
7. Load evidence from document tables
8. Compute server-side facts from all available evidence
9. Select a curated evidence subset for the LLM prompt
10. Build a strict JSON template
11. Call OpenAI Responses API
12. Retry once if model output is not valid JSON
13. Post-process and enforce server-computed facts
14. Insert a row into `case_extract_runs`
15. Optionally call `run_validation_v1`
16. Return extraction result, validation result, and debug metadata

---

## What It Reads

### `cases`

The function loads the target case using:

- `id`

It then reads the full case row for use in extraction.

### `case_intake`

Loads the latest intake row for the case by:

- highest `version`
- latest `created_at`

### `case_narratives`

Loads the latest narrative row for the case by:

- latest `created_at`

### `case_documents`

Reads document metadata for the case, including:

- `id`
- `filename`
- `verified_document_type`
- `processing_status`
- `is_processed`

### `case_document_extractions`

Reads prior document extraction outputs, including:

- `id`
- `document_id`
- `confidence`
- `extracted_json`
- `extracted_text`
- `created_at`

The function keeps the best extraction per document using:

- highest confidence
- latest timestamp as tie-breaker

---

## What It Writes

### `case_extract_runs`

Inserts a new extraction run with:

- `case_id`
- `extract_json`
- `missing_fields`
- `model_name`
- `prompt_version`
- `intake_id`

### Validation RPC

If validation is not skipped, the function calls:

- `run_validation_v1`

using:

- `p_extract_run_id`

This returns a validation run ID when successful.

---

## Evidence Handling

The function uses a **two-tier evidence approach**.

### Tier 1 - All Evidence for Server Computation

It loads the best available extraction for every document in the case and uses that full evidence set to compute facts such as:

- institution name guess
- reported loss
- transaction totals
- reported-to-police date
- reported-to-institution date

### Tier 2 - Curated Evidence for the Prompt

It selects a smaller subset of documents for the LLM prompt.

Prompt evidence selection rules include:

- maximum of `16` documents
- snippet size capped at about `900` characters per document
- higher preference for police, bank, statement, dispute, form, SMS, and phishing/email evidence
- confidence contributes to ranking

This keeps the prompt focused while preserving broader server-side evidence computation.

---

## OpenAI Extraction

The function calls the OpenAI Responses API and requests strict JSON output.

### Model

Uses:

- `CASE_EXTRACT_MODEL`, or
- `gpt-4.1-mini` by default

### Extraction Rules Given to the Model

The system prompt requires the model to:

- return only valid JSON
- match the supplied template exactly
- avoid extra keys
- use `null` when unknown
- avoid legal conclusions
- avoid inventing documents

### Retry Logic

If the first model output is not valid JSON:

- the function performs one retry
- the retry prompt includes the invalid prior output
- the function again asks for only a valid JSON object

---

## JSON Template Produced

The extraction template includes these top-level areas:

- `losses`
- `timeline`
- `case_meta`
- `evidence_status`
- `customer_actions`
- `institution_actions`
- `incident_date`
- `reported_loss`

### Timeline Fields

Includes:

- `incident_at`
- `discovered_at`
- `reported_to_police_at`
- `reported_to_institution_at`

### Case Metadata Fields

Includes:

- `claim_type`
- `claim_amount`
- `jurisdiction`
- `claim_currency`
- `institution_name`

### Evidence Status Fields

Includes:

- `confidence`
- `missing_facts`
- `documents_missing`
- `documents_present`

### Customer Actions

Includes fields such as:

- `shared_otp`
- `provided_credentials`
- `clicked_phishing_link`
- `approved_push_notification`
- `installed_remote_access_software`

### Institution Actions

Includes fields such as:

- `payee_added`
- `limits_changed`
- `step_up_authentication_used`
- `transaction_block_attempted`

---

## Server-Computed Facts

Before the LLM response is accepted, the function computes several facts directly from evidence.

### Institution Name Guess

It scans evidence text for institution keywords, including:

- `DBS`
- `POSB`
- `OCBC`
- `UOB`
- `CITIBANK`

It then chooses the best-scoring institution guess.

### Reported Loss

It extracts transactions from evidence and computes loss by:

1. collecting transactions from document extraction JSON
2. normalising amounts and currencies
3. deduplicating transactions
4. dropping likely noise transactions such as:
   - declined
   - reversed
   - refund
5. summing totals by currency
6. preferring case claim amount when present and non-zero

The reported loss object includes:

- `amount`
- `currency`
- `source`

Possible sources include:

- `case_claim_amount`
- `sum_transactions_deduped_filtered`
- `unknown`

### Reported-to-Police Date

The function searches evidence for police-related keywords such as:

- `POLICE REPORT`
- `REPORT TO POLICE`
- `SPF`
- `SINGAPORE POLICE`
- `E-REPORT`
- `POLICE CASE`

It extracts nearby dates and scores candidates by keyword relevance, document type, confidence, and position.

### Reported-to-Institution Date

The function applies a more nuanced institution-reporting strategy.

It prioritises **first-report** language over acknowledgements and late-stage outcome language.

Examples of first-report phrases include:

- `WE RECEIVED YOUR SCAM REPORT`
- `WE HAVE RECEIVED YOUR REPORT`
- `THANK YOU FOR REPORTING`
- `SCAM REPORT SUBMITTED`
- `REFERENCE NUMBER`
- `DISPUTE SUBMITTED`
- `TRANSACTION DISPUTE`

It prefers the **earliest plausible date** on or after incident date when first-report candidates exist.

It also applies type-aware scoring so that bank communications and dispute forms outrank later official responses and decisions.

### Date Parsing Supported

The function can parse nearby dates in formats such as:

- `YYYY-MM-DD`
- `DD/MM/YYYY`
- month-name formats such as `16 Oct 2025`
- French month-name formats such as `16 octobre 2025`

---

## Enforcement of Server Facts

After the LLM returns JSON, the function post-processes the result and enforces server-computed values.

It ensures these values are applied when available:

- `reported_loss.amount`
- `reported_loss.currency`
- `case_meta.institution_name` if missing
- `timeline.reported_to_police_at`
- `timeline.reported_to_institution_at`

It also ensures validator-compatible keys exist, including:

- `incident_date`
- `reported_loss`

If no `losses` array is present but server-computed loss exists, the function creates a summary loss item.

It also ensures default structures exist for:

- `timeline`
- `case_meta`
- `evidence_status`
- `customer_actions`
- `institution_actions`

---

## Missing Fields Tracking

Before inserting the extraction run, the function records missing required fields.

It specifically checks:

- `incident_date`
- `reported_loss.amount`
- `case_meta.institution_name`

Any missing values are written into `case_extract_runs.missing_fields`.

---

## Status and Diagnostics

The function generates:

- `request_id`
- current `stage`
- an array of stage markers in `debug_marks`

Stage markers are used for diagnostic tracing and include timestamps and optional metadata.

Examples of stage names include:

- `01_env`
- `02_parse`
- `03_case`
- `04_intake`
- `05_narrative`
- `06_evidence_all_start`
- `06b_server_compute_start`
- `08_openai_start`
- `09_insert_extract_run_start`
- `10_rpc_start`

---

## Response Behaviour

### Healthcheck Response

```json
{
  "ok": true,
  "version": "run_case_extract_v3::v2.1.3::two-tier-evidence+loss-keyword-override+txn-dedupe-filter+reporting-dates(first-report+type-aware)::atomic-rpc+stages",
  "request_id": "uuid"
}
```

### Successful Extraction With Validation

Returns fields including:

- `ok`
- `version`
- `request_id`
- `stage`
- `extract_run`
- `validation_run_id`
- `rpc_error`
- `evidence_docs_used`
- `server_computed`
- `debug_counts`
- `debug_marks`

### Successful Extraction With Validation Skipped

Returns the same extraction payload but with:

- `validation_run_id: null`
- warning indicating validation was skipped

### Successful Extraction But Validation RPC Failed

The function still returns `ok: true` for the extraction itself and includes:

- `validation_run_id: null`
- `rpc_error`
- warning indicating validation failed or timed out

### Fatal Error Response

On unhandled errors, returns:

- `ok: false`
- `version`
- `request_id`
- `stage`
- `error`

with HTTP `500`.

---

## Why It Exists

Without this function:

- case evidence remains fragmented across tables
- extraction quality depends entirely on raw model inference
- important dates and losses may be inconsistently inferred
- downstream validation lacks a consistent extraction run payload
- evidence sent to the model may be noisy or oversized

With this function:

- evidence is consolidated into one case extraction
- server-computed facts can override weaker model guesses
- prompt evidence is curated while broader evidence is still used
- missing critical fields are tracked explicitly
- extraction and validation can run as one controlled workflow
- debugging is easier through stage markers and structured return payloads

---

## Tier / Access

**Internal only**

This function should not be exposed directly to end users.

It uses:

- service-role Supabase access
- internal evidence tables
- OpenAI model calls
- internal validation RPCs

It is best suited for:

- backend orchestration
- admin-controlled workflows
- queue or trigger-driven processing
- internal case pipeline operations

---

## Dependencies

- Supabase Edge Functions
- `@supabase/supabase-js`
- OpenAI Responses API
- `cases`
- `case_intake`
- `case_narratives`
- `case_documents`
- `case_document_extractions`
- `case_extract_runs`
- `run_validation_v1`

---

## Risks

- server-side heuristics may still choose the wrong institution or date in ambiguous cases
- curated prompt evidence may omit useful low-ranked documents
- transaction deduplication rules may suppress valid edge-case transactions
- keyword-based reporting-date detection may miss unusual wording
- OpenAI output can still fail JSON parsing even with retry
- validation may fail independently after extraction succeeds
- debug metadata may expose more internal processing detail than desired if surfaced too broadly

---

## Suggested Improvements

- add explicit auth guardrails for invocation
- add idempotency handling for repeat requests
- persist more detailed evidence provenance for server-computed facts
- add better observability for extraction failures and retries
- track model usage and cost per extraction run
- broaden institution detection patterns
- add more robust multilingual reporting-date detection
- add queue-based orchestration for heavy workloads
- version the extraction schema independently from the prompt version

---

## Example Request

```json
{
  "case_id": "123e4567-e89b-12d3-a456-426614174000",
  "skip_validation": false
}
```

## Example Success Response

```json
{
  "ok": true,
  "version": "run_case_extract_v3::v2.1.3::two-tier-evidence+loss-keyword-override+txn-dedupe-filter+reporting-dates(first-report+type-aware)::atomic-rpc+stages",
  "request_id": "uuid",
  "stage": "10_rpc_ok",
  "extract_run": {
    "id": "uuid",
    "case_id": "uuid"
  },
  "validation_run_id": "uuid",
  "rpc_error": null,
  "evidence_docs_used": ["uuid-1", "uuid-2"],
  "server_computed": {
    "institution_name_guess": "DBS/POSB",
    "reported_loss": {
      "amount": 5000,
      "currency": "SGD",
      "source": "case_claim_amount"
    }
  },
  "debug_counts": {
    "all_unique_docs": 8,
    "prompt_docs": 6
  }
}
```
