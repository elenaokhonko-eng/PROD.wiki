# case_validation_runs table

## Purpose
The `case_validation_runs` table stores the results of validating extracted data before it is used for decisioning.

It acts as a **quality control layer** between:
→ extraction (case_extract_runs)  
→ decisioning (case_decision_runs)  

---

## Key Concept

AI extraction is not perfect.

This table captures:
- missing information
- ambiguities
- questions that must be resolved

It enables:
→ human-in-the-loop workflows  
→ user clarification loops  

---

## Core Fields

### Identity
- `id` — unique validation run ID
- `case_id` — parent case

---

### Pipeline Links
- `extract_run_id` — source extraction
- `intake_id` — related intake

---

### Validation Results
- `missing_fields` — required data not found
- `ambiguities` — unclear or conflicting data
- `questions_to_user` — questions for clarification

---

### Summary
- `validation_summary` — human-readable explanation
- `status` — validation status (pending, resolved, etc.)
- `is_valid` — whether data is sufficient for next stage

---

### Model Tracking
- `model_name`
- `prompt_version`
- `schema_version`

---

### Raw Output
- `raw_output` — full model response
- `error_message` — errors if validation failed

---

### Metadata
- `source`
- `created_at`

---

## How It Is Used

Validation runs are:

1. Triggered after extraction
2. Used to:
   - identify missing or weak data
   - generate user clarification questions
   - gate progression to decisioning

---

## Relationship to Other Tables

- `case_extract_runs` → produces extracted data
- `case_validation_runs` → checks quality and completeness
- `case_decision_runs` → consumes validated data

This is a **critical gating layer**.

---

## Design Significance

This table enables:

- **controlled progression of cases**
- **user feedback loops**
- **higher-quality decisioning**
- **reduced hallucination risk**

It is essential for:
→ trust  
→ accuracy  
→ regulatory defensibility  

---

## Important Pattern

Do NOT skip validation.

Decisioning should only proceed when:
→ `is_valid = true`

---

## Risks / Things to Watch

- ignoring `missing_fields`
- weak or unclear `questions_to_user`
- inconsistent validation criteria
- allowing invalid data into decision stage