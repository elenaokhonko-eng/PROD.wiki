# case_extract_runs table

## Purpose
The `case_extract_runs` table stores the output of AI extraction processes.

Each record represents a **single extraction attempt** on a case using a specific model and prompt.

This is where:
→ raw inputs (documents + intake + narratives)  
become  
→ structured machine-readable data  

---

## Key Concept

Extraction is not one-time.

A case can have **multiple extract runs**, for example:
- different models (Gemini, GPT, etc.)
- different prompt versions
- retries or improvements

This table tracks all of them.

---

## Core Fields

### Identity
- `id` — unique extract run ID
- `case_id` — parent case

---

### Extraction Output
- `extract_json` — structured output from the model

---

### Missing Information
- `missing_fields` — fields the model could not extract

---

### Model Tracking
- `model_name` — which model was used
- `prompt_version` — version of the prompt

---

### Pipeline Links
- `intake_id` — related intake input

---

### Metadata
- `created_at`

---

## How It Is Used

Extract runs are:

1. Triggered by:
   - Edge Functions (e.g. run_case_extract_v1/v2/v3)

2. Consumed by:
   - decision pipelines
   - narrative generation
   - event extraction
   - reporting

---

## Relationship to Other Tables

- `case_documents` → raw evidence input
- `case_intake` → structured intake input
- `case_extract_runs` → structured extracted data
- `case_events` → normalized timeline derived from extraction

---

## Design Significance

This table enables:

- **multi-model experimentation**
- **prompt iteration tracking**
- **reproducibility of AI outputs**
- **auditability of extraction logic**

This is critical for:
→ debugging  
→ regulatory defensibility  
→ model comparison  

---

## Important Pattern

Do NOT overwrite extraction results.

Always:
→ create a new extract run

This preserves:
- history
- model comparison
- traceability

---

## Risks / Things to Watch

- inconsistent `extract_json` schema
- lack of validation on extracted data
- not tracking prompt versions properly
- relying on latest run without evaluation