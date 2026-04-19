# case_decision_runs table

## Purpose

`case_decision_runs` stores **versioned outputs of the decision engine** for a case: structured `decision_json`, coarse `eligibility_status`, optional `strength_score_value`, and provenance (`model_name`, `prompt_version`, `extract_run_id`, `validation_run_id`, `created_at`).

Each insert (or controlled update when `force` is used in edge logic) represents one **decision execution** against a particular extraction snapshot.

---

## Key fields (deployed)

| Column | Notes |
|--------|--------|
| `id` | PK |
| `case_id` | FK → `cases` |
| `decision_json` | Required; for `case_decision_v1` must satisfy table CHECKs (includes `eligibility` + `references` with score/status). |
| `eligibility_status` | Coarse label (e.g. low / medium / high banding used by product — align with edge function normalisation). |
| `strength_score_value` | Optional integer score for sorting/filtering. |
| `model_name`, `prompt_version` | Model and prompt lineage. |
| `extract_run_id` | Optional FK → `case_extract_runs`; binds decision to an extract snapshot. |
| `validation_run_id` | Optional FK → `case_validation_runs` (nullable; `ON DELETE SET NULL` in migration). |
| `created_at` | Run timestamp. |

---

## Constraints & idempotency

- **Partial unique index:** `(case_id, extract_run_id)` **unique where** `extract_run_id IS NOT NULL` — prevents duplicate decision rows for the same case + extract pair when extract is set.
- **CHECK** constraints enforce presence of required keys inside `decision_json` when `decision_version` is `case_decision_v1`.

---

## How to read “latest”

Use SQL helper `get_latest_decision_run(p_case_id)` (latest by `created_at DESC`) or mirror that ordering in application code.

---

## Relationship to other tables

| Table | Relationship |
|--------|----------------|
| `case_extract_runs` | Input snapshot (`extract_run_id`). |
| `case_validation_runs` | Optional validation snapshot used at decision time. |
| `case_narratives` | May reference `decision_run_id` for derived narratives. |
| `reports` | `source_decision_run_id` links generated artefacts to a decision run. |
| `case_outcomes` | **Separate** — real-world outcomes; never substitute for `decision_json` in live eligibility. |

---

## Operational notes

- Treat as **append-first**; edge function may **update** an existing row when `force=true` and a row already exists for `(case_id, extract_run_id)` — document operational choice vs pure append-only ideal.
- **RLS** is enabled on the table — confirm policies for each role.

---

## See also

- [[run case decision v1]] — full HTTP contract, evidence ranking, RPC retrieval, score/status enforcement.
- [[GuideBuoy Data Schema Reference]] — design principles and lineage with self-serve report flow.
