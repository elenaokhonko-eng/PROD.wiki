# v_latest_validation view

## Purpose
The `v_latest_validation` view provides the most recent validation result for each case.

It simplifies access to validation state by returning:
→ the latest validation run per case  

This avoids querying historical validation records.

---

## Key Concept

Validation is iterative.

A case may have multiple validation runs over time:
- initial extraction validation
- re-validation after user input
- re-validation after corrections

This view selects:
→ the **latest validation record per case**

---

## What It Contains

- `id` — validation run ID
- `case_id`
- `extract_run_id`
- `intake_id`

---

### Validation Outputs
- `missing_fields`
- `ambiguities`
- `questions_to_user`
- `validation_summary`

---

### Status
- `status`
- `is_valid`
- `error_message`

---

### Metadata
- `source`
- `model_name`
- `prompt_version`
- `schema_version`
- `raw_output`
- `created_at`

---

## How It Is Built

This view likely:

1. partitions by `case_id`
2. orders by `created_at DESC`
3. selects the latest row

Typical implementation:
- window function (ROW_NUMBER / RANK)
- or MAX(created_at) join

---

## How It Is Used

This view is used for:

### 1. UI
- showing current validation state
- displaying questions to user
- highlighting missing fields

---

### 2. Workflow Control
- determining if a case can proceed
- gating next steps in pipeline

---

### 3. Edge Functions
- avoiding duplicate validations
- reading current state quickly

---

## Relationship to Other Tables

- `case_validation_runs` → full history
- `v_latest_validation` → current state

This is a **projection over validation history**.

---

## Design Significance

This view enables:

- **simple access to current state**
- **clean UI logic**
- **efficient workflow checks**

Without this:
→ every consumer must implement “latest record” logic  

---

## Important Pattern

This is a **state view over an event log**.

- table = history (append-only)
- view = current state (latest snapshot)

---

## Risks / Things to Watch

- incorrect “latest” selection logic
- ties on `created_at`
- stale data if view not refreshed properly
- confusion between history vs current state

---

## Recommendation

Ensure the view enforces:

- deterministic latest record selection
- one row per `case_id`

Example strategies:
- ROW_NUMBER() = 1
- DISTINCT ON (Postgres)

---

## Big Picture

This is part of your:

→ **State Layer**

Pipeline becomes:

validation_runs (history)
→ **v_latest_validation (current state)**
→ UI / workflow / decision logic