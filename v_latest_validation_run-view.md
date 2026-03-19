# v_latest_validation_run view

## Purpose
The `v_latest_validation_run` view returns the latest validation run for each case.

It provides a simplified way to read the current validation status without scanning all historical validation records.

---

## Key Concept

Validation runs are historical records.

This view gives:
- the latest run
- the latest status
- the latest missing fields / ambiguities / user questions

It is a convenience layer for operational use.

---

## What It Contains

### Identity / Links
- `id`
- `case_id`
- `extract_run_id`
- `intake_id`

---

### Validation Results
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

## How It Is Used

This view is used for:

1. showing current validation state in the UI
2. determining whether a case can proceed
3. deciding whether user clarification is required
4. simplifying workflow checks in backend logic

---

## Relationship to Other Tables

- `case_validation_runs` → full history
- `v_latest_validation_run` → latest/current record

This is a projection over validation history.

---

## Design Significance

This view enables:

- **simple “latest state” access**
- **clean workflow logic**
- **fewer repeated joins / ranking queries**

---

## Important Pattern

This is a read model.

- write to `case_validation_runs`
- read current state from `v_latest_validation_run`

Do not treat the view as the source history.

---

## Risks / Things to Watch

- ties in latest-record selection
- confusion with other similarly named latest-validation views
- duplicate logic across views
- unclear rule for “latest”