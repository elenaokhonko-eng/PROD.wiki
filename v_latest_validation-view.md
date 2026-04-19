# v_latest_validation view

## Purpose

`v_latest_validation` is a **read-only projection** over `case_validation_runs` so callers do not each re-implement “pick the latest row” logic.

---

## Deployed definition (important)

In the current migration snapshot, the view is defined as:

```sql
SELECT DISTINCT ON (extract_run_id) …
FROM case_validation_runs
ORDER BY extract_run_id, created_at DESC;
```

So the grain is **one row per `extract_run_id`**, not one row per `case_id`.

- A case can have **many** extract runs over time; each extract run has **at most one** validation row (enforced by `UNIQUE (extract_run_id)` on `case_validation_runs`).
- To answer “what validation applies to the extract the **latest decision** used?”, join through that decision’s `extract_run_id` (same lineage as `get_case_eligibility` / `run_report_selfserve_v1`), not only `case_id`.

---

## Relationship to `v_latest_validation_run`

Today **`v_latest_validation` and `v_latest_validation_run` are identical** in SQL. The duplicate exists so product semantics can diverge later (e.g. “state” vs “debug run”) without breaking callers. Until they differ, treat both as **latest validation per extract run**.

---

## Columns

Mirrors `case_validation_runs`: `id`, `case_id`, `extract_run_id`, `intake_id`, `missing_fields`, `ambiguities`, `questions_to_user`, `validation_summary`, `status`, `source`, `model_name`, `prompt_version`, `schema_version`, `is_valid`, `raw_output`, `error_message`, `created_at`.

---

## Usage

- **UI / gating tied to a known extract** — safe to read this view keyed by `extract_run_id`.
- **Forensics** — use base table `case_validation_runs` for full history.

---

## Risks

- Misinterpreting grain as **per case** will hide older extract validations for the same `case_id`.
- `raw_output` may contain PII — retention and access control matter.
