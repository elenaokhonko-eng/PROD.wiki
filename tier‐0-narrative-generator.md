# Edge Function - `run_tier0_summary_v1`

## Purpose

`run_tier0_summary_v1` generates Tier-0 user-facing narrative outputs from existing case facts, intake data, and timeline narrative content.

It is designed to:

- load core case facts from the `cases` table
- load the latest intake record for the case
- load the latest `timeline_raw` narrative if present
- build a fact-only input snapshot
- call OpenAI to generate a neutral Tier-0 summary
- generate a simple evidence checklist
- write both outputs into `case_narratives`
- update existing generated narratives when the same `source_ref` already exists

This function is part of the early-stage case summarisation workflow. It is intended to create a plain-language user summary without legal conclusions or advanced evidence reasoning.

---

## Function Type

Backend summarisation function  
Internal processing workflow  
Produces user-facing narrative content

---

## Trigger Method

**POST only**

The function rejects non-POST requests with HTTP `405`.

---

## Request Body Example

```json
{
  "case_id": "uuid",
  "prompt_version": "v0.1"
}
```

---

## Inputs

### Fields

#### `case_id` (required)

The case to summarise.

#### `prompt_version` (optional)

Used to build the narrative `source_ref`.

- Default: `v0.1`

The resulting `source_ref` format is:

```text
tier0:<prompt_version>
```

Example:

```text
tier0:v0.1
```

---

## Environment Variables

### Required

- `GUIDEBUOY_URL`
- `GUIDEBUOY_SERVICE_ROLE_KEY`
- `GuideBuoy_EdgeFunction`

These are used for:

- Supabase project connection
- service-role database access
- OpenAI API access

If any are missing, the function throws an error and returns HTTP `500`.

---

## High-Level Flow

1. Validate required environment variables
2. Reject non-POST requests
3. Parse request body
4. Validate `case_id`
5. Load the target case row
6. Load the latest `case_intake` row
7. Load the latest `timeline_raw` narrative from `case_narratives`
8. Build a fact-only input snapshot
9. Call OpenAI to generate strict JSON output
10. Upsert `tier0_summary` into `case_narratives`
11. Upsert `tier0_evidence_checklist` into `case_narratives`
12. Return success with `case_id` and `source_ref`

---

## What It Reads

### `cases`

The function loads one case using `case_id` and reads:

- `id`
- `jurisdiction`
- `institution_name`
- `claim_amount`
- `claim_currency`
- `incident_date`
- `incident_datetime`
- `primary_narrative`

### `case_intake`

The function loads the latest intake row for the case, ordered by `created_at` descending, and reads:

- `id`
- `narrative_text`
- `answers_json`
- `language`
- `created_at`

Only the most recent intake row is used.

### `case_narratives`

The function tries to load the latest narrative row where:

- `case_id` matches
- `narrative_type = "timeline_raw"`

It reads:

- `text_content`

If none exists, `timeline_raw` is treated as `null`.

---

## Input Snapshot Sent to the Model

Before the model call, the function builds an input object with four sections:

### `case`

Contains:

- `id`
- `jurisdiction`
- `institution_name`
- `claim_amount`
- `claim_currency`
- `incident_date`
- `incident_datetime`

### `intake`

Contains, when an intake row exists:

- `intake_id`
- `narrative_text`
- `answers_json`
- `language`

If no intake row exists, this section is `null`.

### `primary_narrative`

Pulled directly from the `cases` table.

### `timeline_raw`

Pulled from the latest `case_narratives` row of type `timeline_raw`, if present.

The function explicitly labels this as a facts-only input snapshot.

---

## OpenAI Generation

The function calls OpenAI through the Chat Completions API.

### Model

Hard-coded model:

- `gpt-4o-mini`

### Generation Settings

- `temperature: 0.2`
- `response_format: { "type": "json_object" }`

### Prompt Rules

The system prompt instructs the model to:

- generate a Tier-0 consumer dispute report
- use only facts in the provided JSON
- not invent dates, amounts, actions, parties, or outcomes
- write `"not provided"` where information is missing
- remain neutral and chronological
- avoid legal conclusions

### Required Output Shape

The model must return strict JSON with:

```json
{
  "summary": "string",
  "evidence_checklist": "string"
}
```

If the API returns no content, or invalid JSON, the function throws an error.

---

## What It Writes

The function writes two records into `case_narratives` using update-if-exists, insert-if-missing logic.

### Narrative 1 - Tier-0 Summary

Written with:

- `narrative_type = "tier0_summary"`
- `title = "Incident summary (Tier-0)"`
- `text_content = llm.summary`

### Narrative 2 - Tier-0 Evidence Checklist

Written with:

- `narrative_type = "tier0_evidence_checklist"`
- `title = "Evidence checklist (Tier-0)"`
- `text_content = llm.evidence_checklist ?? ""`

### Shared Written Fields

Both writes include:

- `case_id`
- `source_ref`
- `version = 1`
- `language`
- `audience = "user"`
- `intake_id`

The `language` defaults to intake language if available, otherwise `en`.

The `intake_id` is copied from the latest intake row when present, otherwise `null`.

---

## Upsert Behavior

The helper function `upsertNarrative` first tries to update an existing row matching:

- `case_id`
- `narrative_type`
- `source_ref`

If no row is updated, it inserts a new row.

This means the function behaves like an application-level upsert keyed by:

- case
- narrative type
- source reference

This allows the same prompt version to be rerun without creating duplicates for the same generated narrative type.

---

## Output Response

On success, the function returns:

```json
{
  "ok": true,
  "case_id": "uuid",
  "source_ref": "tier0:v0.1"
}
```

### Returned Fields

- `ok`
- `case_id`
- `source_ref`

On failure, the function returns:

```json
{
  "ok": false,
  "error": "..."
}
```

with HTTP `500`.

If `case_id` is missing, it returns the same JSON error shape with HTTP `400`.

---

## Why It Exists

Without this function:

- early-stage case information remains scattered across tables
- users may not receive a consistent incident summary
- intake and timeline content are not automatically turned into a clean narrative
- evidence follow-up prompts may be inconsistent
- frontends would need to assemble raw facts themselves

With this function:

- raw case and intake facts are consolidated into a readable Tier-0 narrative
- the summary stays grounded in stored facts only
- the evidence checklist can guide the user on what to provide next
- generated narratives are stored centrally in `case_narratives`
- the same prompt version can refresh content without uncontrolled duplication

---

## Tier / Access

This function creates **Tier-0** content.

That means:

- it is intended for the basic summary layer
- it avoids legal conclusions
- it does not perform decisioning
- it does not retrieve regulatory clauses
- it does not rely on advanced evidence analysis

Operationally, it is still an internal backend function because it uses:

- service-role database access
- direct OpenAI API calls
- internal narrative storage

It may be invoked by backend orchestration, controlled frontend actions, or workflow triggers.

---

## Dependencies

- Supabase Edge Functions
- `@supabase/supabase-js`
- OpenAI Chat Completions API
- `cases`
- `case_intake`
- `case_narratives`

---

## Risks

- the function depends on a service-role key, so direct public exposure would be risky
- there is no explicit auth guard inside the function itself
- update-then-insert upsert logic is not fully atomic under concurrent calls
- `version` is hard-coded to `1`
- the model is hard-coded to `gpt-4o-mini`
- the function does not validate whether returned strings are empty or low quality
- if the latest intake row is incomplete, the generated summary may still be sparse
- the function does not store the raw model response or prompt for auditability
- the function assumes `response_format: json_object` is sufficient and does not implement retry logic for malformed JSON

---

## Suggested Improvements

- add explicit auth guardrails before execution
- add idempotency or locking for concurrent runs
- make the model configurable through an environment variable
- store prompt version and model name more explicitly in output metadata
- add retry logic for invalid model JSON
- add better validation for summary quality and checklist quality
- store provenance metadata for which inputs were used
- support version incrementing rather than fixed `version = 1`
- add structured observability for model latency and failures

---

## Current Hard-Coded Defaults

- default `prompt_version`: `v0.1`
- source reference prefix: `tier0:`
- summary model: `gpt-4o-mini`
- temperature: `0.2`
- language fallback: `en`
- narrative version written: `1`
- audience written: `user`

---

## Example Request

```json
{
  "case_id": "123e4567-e89b-12d3-a456-426614174000",
  "prompt_version": "v0.1"
}
```

## Example Success Response

```json
{
  "ok": true,
  "case_id": "123e4567-e89b-12d3-a456-426614174000",
  "source_ref": "tier0:v0.1"
}
```
