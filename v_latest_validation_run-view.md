# v_latest_validation_run view

## Purpose

`v_latest_validation_run` is documented as a **convenience projection** for the most recent validation row tied to an **extraction run**, including `raw_output` and errors — useful for QA and internal tooling.

---

## Deployed definition (current)

In the checked-in migration, this view is **the same** as [[v_latest validation view]]:

- `DISTINCT ON (extract_run_id) … ORDER BY extract_run_id, created_at DESC` over `case_validation_runs`.

So both views currently return **one row per `extract_run_id`**, with identical columns.

---

## Intended future differentiation (non-binding)

Product intent may eventually split:

| View | Possible future intent |
|------|-------------------------|
| `v_latest_validation` | Stable “state” for orchestration / UI |
| `v_latest_validation_run` | Full fidelity including experimental runs |

Until a migration changes the definitions, **do not rely on them being different**.

---

## Usage notes

- Prefer **`extract_run_id`** from the decision or extract you are reasoning about, then look up the matching row in this view (or use `case_validation_runs` directly).
- Not a substitute for the append-only history table when auditing “what changed over time?”.
