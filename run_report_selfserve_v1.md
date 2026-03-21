# Edge Function - `run_report_selfserve_v1`

## Purpose

`run_report_selfserve_v1` generates a structured self-serve complaint report from the latest case decision and its linked case extraction.

It is designed to:

- run without JWT authentication
- require a simulation key in the request body
- reuse an existing report for the case unless `force = true`
- load the latest `case_decision_runs` row for the case
- load the linked `case_extract_runs` row
- build a report input from `extract_json`, `decision_json`, and derived facts
- call OpenAI to generate a strict JSON self-serve report
- apply server-side safety rewrites and normalization
- insert the final report into `public.reports` with status `COMPLETED`

This function is part of the self-serve report generation workflow. It produces a complaint-style report intended for a bank complaints team, written in first person and constrained by strict server guardrails.

---

## Function Type

Backend report-generation function  
Internal processing workflow  
Produces user-facing report content

---

## Trigger Method

**POST only**

The function rejects all non-POST requests with HTTP `405`.

---

## Authentication Model

This function explicitly runs in **no-JWT mode**.

Instead of bearer-token authentication, it requires:

- `simulation_key` in the request body
- `SIMULATION_KEY` in environment secrets

If the provided simulation key does not match the secret, the function returns:

```json
{
  "ok": false,
  "error": "missing_or_invalid_simulation_key"
}
```

with HTTP `401`.

---

## Request Body Example

```json
{
  "case_id": "uuid",
  "force": false,
  "prompt_version": "selfserve_v1.6_exec_summary_normalize_and_checklist_fix",
  "simulation_key": "secret",
  "user_id": "uuid-or-null"
}
```

---

## Inputs

### Fields

#### `case_id` (required)

The case for which to generate the self-serve report.

#### `force` (optional)

Controls reuse behavior.

- `false` -> reuse the most recent existing report for the case if available
- `true` -> generate a new report even if one already exists

#### `prompt_version` (optional)

Prompt-version label passed into the model instructions and returned in debug output.

- Default: `selfserve_v1.6_exec_summary_normalize_and_checklist_fix`

#### `simulation_key` (required)

Shared secret used instead of JWT authentication.

#### `user_id` (optional)

User identifier written into the inserted report row if provided.

---

## Environment Variables

### Required

- `SUPABASE_URL`
- `SUPABASE_SERVICE_ROLE_KEY`
- `GuideBuoy_EdgeFunction`
- `SIMULATION_KEY`

### Optional

- `SELF_SERVE_REPORT_MODEL`

Default model if not provided:

- `gpt-4.1-mini`

If any required secret is missing, the function returns plain text with HTTP `500`.

---

## High-Level Flow

1. Validate required environment variables
2. Reject non-POST requests
3. Parse request body
4. Validate `simulation_key`
5. Validate `case_id`
6. Reuse the latest existing report for the case if `force = false`
7. Load the latest `case_decision_runs` row for the case
8. Load the linked `case_extract_runs` row using `extract_run_id`
9. Build the report input from decision data, extraction data, and derived facts
10. Call OpenAI Responses API with a locked JSON schema
11. Enforce server-side invariants on report metadata
12. Apply broad text scrub guardrails
13. Apply fact-derived guardrails for authorisation and payee attribution
14. Enrich missing facts with confirmation requests
15. Run final sanitization and enum enforcement
16. Normalize lists, defaults, and disputed transactions
17. Insert the report into `reports`
18. Return the completed report JSON with debug metadata

---

## Report Schema

The function uses a locked schema version:

- `self_serve_report_v1`

The server also enforces:

- `report_version = "self_serve_report_v1"`

### Required Top-Level Fields

- `report_version`
- `case_id`
- `generated_at`
- `title`
- `executive_summary`
- `timeline`
- `scam_nature`
- `disputed_transactions`
- `totals`
- `key_responsibility_points`
- `requested_resolution`
- `evidence_checklist`
- `disclaimers`
- `limitations`
- `missing_facts`

### Timeline Item Shape

Each timeline entry contains:

- `at`
- `label`
- `detail`

### Disputed Transaction Shape

Each disputed transaction contains:

- `label`
- `amount`
- `currency`
- `authorised`
- `notes`

The `authorised` field is later enforced server-side to only allow:

- `yes`
- `no`
- `unclear`
- `null`

### Totals Shape

`totals` contains:

- `total_amount`
- `currency`

---

## What It Reads

### `reports`

The function checks for the latest report for the case when `force = false` and reads:

- `id`
- `user_id`
- `case_id`
- `status`
- `report_json`
- `created_at`
- `updated_at`

If a report already exists and contains `report_json`, it is returned immediately.

### `case_decision_runs`

The function loads the latest decision row for the case and reads:

- `id`
- `case_id`
- `decision_json`
- `extract_run_id`
- `created_at`

If no decision row exists, the function returns HTTP `404`.

### `case_extract_runs`

The function loads the extraction row referenced by `decisionRun.extract_run_id` and reads:

- `id`
- `case_id`
- `extract_json`
- `missing_fields`
- `created_at`

If no extract row exists, the function returns HTTP `404`.

---

## What It Writes

### `reports`

The function inserts a new row with:

- `user_id`
- `case_id`
- `status = "COMPLETED"`
- `report_json`
- `created_at`
- `updated_at`

It does not update an existing report row. Reuse happens only by returning the latest prior report when `force = false`.

---

## Idempotency and Reuse Behavior

The function uses **latest report by case** as its practical reuse rule.

### When `force = false`

It selects the latest `reports` row for the case:

- ordered by `created_at` descending
- limited to one row

If that row contains `report_json`, the function returns it and does not generate a new report.

### When `force = true`

It skips reuse and always generates and inserts a fresh report row.

This means report generation is append-only when forced.

---

## Model Input Construction

The function builds a model input object from:

- `case_id`
- `user_id`
- `extract_run_id`
- `decision_run_id`
- `extract_json`
- `decision_json`
- `missing_fields`

It also derives a compact `derived` block with fields such as:

- `institution_name`
- `jurisdiction`
- `claim_type`
- `incident_at`
- `discovered_at`
- `reported_to_institution_at`
- `losses`
- `currency`

These values are taken mainly from:

- `extract_json.case_meta`
- `extract_json.timeline`
- `extract_json.losses`

---

## OpenAI Report Generation

The function calls the OpenAI Responses API.

### Model

Uses:

- `SELF_SERVE_REPORT_MODEL`, or
- `gpt-4.1-mini` by default

### Generation Settings

- `temperature: 0.2`

### Output Format

The function requires strict JSON schema output using:

- `text.format.type = "json_schema"`
- schema name: `self_serve_report_v1`

### Prompt Rules

The system instructions require the model to:

- write in first person as the complainant
- use only `extract_json` and `decision_json`
- not invent facts
- use `null` or `unclear` when facts are missing
- add missing information to `missing_facts`
- avoid legal conclusions and predictions
- avoid asserting bank or scammer actions unless explicitly confirmed
- avoid the word `unauthorized`
- describe OTP, credential, or phishing-link involvement neutrally
- keep tone factual and respectful
- aim the output at a bank complaints team
- include disclaimers and limitations

---

## Server-Side Invariants

After model generation, the server overwrites:

- `report_version`
- `case_id`
- `generated_at`

These become server-authoritative regardless of the model output.

---

## Guardrail Layers

The function applies several post-generation guardrails by walking all strings in the report and rewriting risky phrasing.

### Legal Conclusion Removal

It rewrites statements such as:

- the bank is liable
- the bank is not liable
- likely to be reimbursed
- unlikely to be refunded

into neutral assessment language.

### Unauthorized Language Neutralization

It rewrites terms such as:

- `unauthorized`
- `unauthorised transactions`
- `unauthorized transfers`

into more neutral terms such as:

- `disputed`
- `disputed transfers`
- `loss due to scam`

### Bank Action Assertion Neutralization

It rewrites claims about absent controls into confirmation requests.

Examples include converting phrases like:

- lack of transaction block attempt
- no step-up authentication was used
- bank did not attempt to block

into requests such as:

- Please confirm whether any transaction monitoring/blocks were triggered
- Please confirm whether any step-up authentication/additional verification was triggered

### Authorisation Narrative Neutralization

It removes wording that implies the user knowingly authorised the transfers and rewrites that language into neutral scam-loss phrasing.

### Payee Attribution Neutralization

If a new payee was added but the responsible agent is unknown, the function rewrites attribution claims so it does not say:

- the bank added the payee
- the scammer added the payee

Instead it uses neutral language such as:

- a new payee was added

### Artefact Cleanup

It fixes awkward text artefacts such as malformed plural phrases and glued sentences.

### Checklist-Specific Cleanup

It applies extra cleanup to evidence checklist items to remove repeated or malformed wording.

---

## Fact-Derived Guardrails

The function computes additional protections from extraction facts.

### OTP / Credentials / Link Rule

If any of these are explicitly true in `extract_json.customer_actions`:

- `shared_otp`
- `provided_credentials`
- `clicked_phishing_link`

then every disputed transaction is forced to:

- `authorised = "unclear"`

and a neutral note is appended explaining that the user did not intend the transfers and was deceived during the phishing incident.

### Payee Agent Unknown Rule

If:

- `institution_actions.payee_added = true`
- `institution_actions.payee_added_agent` is unknown or blank

then the function:

- strips attribution claims about who added the payee
- adds missing-facts requests asking for channel, device, IP, time, and alert details

### Controls Confirmation Requests

The function always enriches `missing_facts` with requests for:

- confirmation of step-up authentication or additional verification
- confirmation of monitoring, blocks, and investigation findings

These are phrased as confirmation requests rather than accusations.

---

## Authorised Enum Enforcement

For every item in `disputed_transactions`, the function enforces:

- `yes`
- `no`
- `unclear`
- `null`

If the model returns any other value:

- the original value is moved into transaction notes as context
- `authorised` is reset to `unclear`

If `authorised` is a non-string non-null value, it is also reset to `unclear`.

---

## Final Shaping and Defaults

The function then normalizes the report structure.

### Default Containers

It ensures these fields are present with safe defaults:

- `title`
- `executive_summary`
- `timeline`
- `disputed_transactions`
- `key_responsibility_points`
- `requested_resolution`
- `evidence_checklist`
- `disclaimers`
- `limitations`
- `missing_facts`

### List Dedupe

It deduplicates:

- `key_responsibility_points`
- `requested_resolution`
- `evidence_checklist`
- `disclaimers`
- `limitations`
- `missing_facts`

Dedupe uses normalized text keys so near-duplicates collapse.

### Transaction Limits

The function limits `disputed_transactions` to at most:

- `5` items

### Transaction Defaults

For each disputed transaction:

- empty labels become `Disputed transfer(s) due to phishing scam`
- labels are artefact-cleaned
- non-string notes become strings or `null`
- missing authorisation defaults to `unclear`

---

## Response Behavior

### Reused Existing Report

When an existing report is reused, the function returns:

- `ok: true`
- `reused: true`
- `report_id`
- `case_id`
- `user_id`
- `status`
- `report_json`

### Newly Generated Report

When a report is generated, the function returns:

- `ok: true`
- `reused: false`
- `report_id`
- `case_id`
- `user_id`
- `status`
- `report_json`
- `debug`

### Debug Payload

The debug section includes:

- `decision_run_id`
- `extract_run_id`
- `prompt_version`
- `model`

It also returns derived booleans and facts such as:

- `payee_added`
- `payee_added_agent`
- `provided_otp_or_creds_or_link`
- `step_up_authentication_used`
- `transaction_block_attempted`

### Fatal Errors

On failures, the function returns plain text with HTTP `500`.

The error response includes:

- error name
- message
- stack trace when available

---

## Why It Exists

Without this function:

- self-serve reports would have to be assembled manually from extraction and decision outputs
- complaint language might drift into legal conclusions or unsafe assertions
- transaction authorisation wording could become misleading
- payee attribution might be stated more strongly than the facts allow
- repeated prompt output could contain duplicate checklist or disclaimer items
- the final report might not follow a stable schema

With this function:

- extraction and decision outputs are converted into a structured complaint report
- output is constrained by a locked JSON schema
- server-side guardrails reduce legal-risky or over-assertive phrasing
- disputed transaction wording is normalized
- checklist, disclaimer, and limitation lists are deduplicated
- final report rows are stored centrally in `reports`

---

## Tier / Access

This function generates a **self-serve report**.

It is not Tier-0 summary logic and it is not a decisioning function by itself. It relies on earlier pipeline outputs from:

- `case_extract_runs`
- `case_decision_runs`

Operationally, it is still an internal backend function because it uses:

- service-role Supabase access
- a simulation shared secret instead of JWT
- direct OpenAI API calls
- internal decision and extract outputs

It is suited for:

- controlled backend workflows
- internal testing
- simulation mode report generation
- tightly controlled frontend orchestration only if wrapped by stronger auth

---

## Dependencies

- Supabase Edge Functions
- `@supabase/supabase-js`
- OpenAI Responses API
- `reports`
- `case_decision_runs`
- `case_extract_runs`

---

## Risks

- the function uses no JWT and relies entirely on a shared simulation key
- the simulation key is passed in the request body, which may be risky if not tightly controlled
- reuse is by latest case report only, not by prompt version or decision version
- forced regeneration always inserts a new report row, which can create multiple completed reports per case
- string-rewrite guardrails may occasionally over-normalize nuanced wording
- fatal errors return plain text instead of structured JSON
- there is no explicit rate limiting or request idempotency token
- the function assumes prior extraction and decision stages are already correct and complete

---

## Suggested Improvements

- add real auth guardrails instead of simulation-key-only access
- move simulation mode behind a safer internal wrapper
- add structured JSON error responses
- store model name and prompt version directly in the report row for auditability
- add request-level idempotency keys
- consider versioned report records or soft supersession rules
- persist more provenance about which decision and extract facts shaped each section
- add observability for which guardrails triggered on each run
- make reuse aware of prompt version and model version

---

## Current Hard-Coded Defaults

- report schema version: `self_serve_report_v1`
- default model: `gpt-4.1-mini`
- default prompt version: `selfserve_v1.6_exec_summary_normalize_and_checklist_fix`
- OpenAI temperature: `0.2`
- maximum disputed transactions kept: `5`

---

## Example Request

```json
{
  "case_id": "123e4567-e89b-12d3-a456-426614174000",
  "force": false,
  "prompt_version": "selfserve_v1.6_exec_summary_normalize_and_checklist_fix",
  "simulation_key": "secret",
  "user_id": "123e4567-e89b-12d3-a456-426614174111"
}
```

## Example Success Response

```json
{
  "ok": true,
  "reused": false,
  "report_id": "uuid",
  "case_id": "uuid",
  "user_id": "uuid",
  "status": "COMPLETED",
  "report_json": {
    "report_version": "self_serve_report_v1",
    "case_id": "uuid",
    "generated_at": "2026-03-21T00:00:00.000Z",
    "title": "Complaint Report",
    "executive_summary": "I was deceived during a phishing scam which resulted in disputed transfers and loss.",
    "timeline": [],
    "scam_nature": "Phishing scam",
    "disputed_transactions": [],
    "totals": {
      "total_amount": null,
      "currency": null
    },
    "key_responsibility_points": [],
    "requested_resolution": [],
    "evidence_checklist": [],
    "disclaimers": [],
    "limitations": [],
    "missing_facts": []
  },
  "debug": {
    "decision_run_id": "uuid",
    "extract_run_id": "uuid",
    "prompt_version": "selfserve_v1.6_exec_summary_normalize_and_checklist_fix",
    "model": "gpt-4.1-mini",
    "derived": {
      "payee_added": null,
      "payee_added_agent": null,
      "provided_otp_or_creds_or_link": false,
      "step_up_authentication_used": null,
      "transaction_block_attempted": null
    }
  }
}
```
