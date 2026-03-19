# reports table

## Purpose
The `reports` table stores **generated outputs delivered to the user**.

These are structured reports produced by the system based on:
- extracted evidence
- validated inputs
- decision engine outputs

This is the **primary user-facing artifact layer**.

---

## Key Concept

This table represents:

→ “What the system produced for the user”

While:

- `case_document_extractions` → raw structured data  
- `v_latest_validation` → cleaned/validated data  
- `case_decision_runs` → reasoning & decisions  

👉 `reports` = **final packaged output**

---

## Core Fields

### Identity
- `id`
- `user_id`
- `case_id`

---

### Report Type
- `report_type`

Examples:
- `case_summary` (Tier 0)
- `self_serve_report` (Tier 1)
- `escalation_pack` (Tier 2)

---

### Status
- `status`

Typical values:
- `draft`
- `generating`
- `completed`
- `failed`

---

### Report Content
- `report_json`

Structured output containing:
- narrative
- findings
- recommendations
- citations
- next steps

---

### Decision Link
- `source_decision_run_id`

Links the report to:
→ the decision engine output used to generate it

---

### Idempotency / Versioning
- `inputs_hash`

Used to:
- detect duplicate generation
- ensure reproducibility
- avoid unnecessary recomputation

---

### Metadata
- `created_at`
- `updated_at`

---

## How It Is Used

### 1. User Output Delivery

This is what users:
- read
- download
- act on

---

### 2. Tier Differentiation (CRITICAL)

Each report type corresponds to a product tier:

| Tier | Report |
|------|-------|
| free | basic summary |
| self_serve_report | structured report + evidence |
| escalation_pack | full decision + escalation-ready output |

---

### 3. Regeneration / Idempotency

Before generating a report:

- check `inputs_hash`
- reuse existing report if identical

---

### 4. Auditability

Reports should always be traceable to:
- inputs
- decision runs
- entitlements

---

## Relationship to Other Tables

- `cases` → parent entity  
- `case_decision_runs` → source reasoning  
- `evidence` / `case_documents` → supporting data  
- `case_entitlements` → determines allowed report types  

---

## Design Significance

This table enables:

- **product output layer**
- **tiered deliverables**
- **reproducible AI outputs**
- **user value realisation**

This is where your product becomes tangible.

---

## Important Pattern

Reports should be:

- deterministic (same inputs → same output)
- versionable (track changes over time)
- tied to decision runs
- aligned with entitlement rules

---

## Critical Rule

Report generation must be gated by:

- `case_entitlements`
- NOT frontend logic

Example:

```text
if NOT allow_report_generation:
    block