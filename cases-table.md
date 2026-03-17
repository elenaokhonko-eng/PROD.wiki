# cases table

## Purpose
The `cases` table is the central entity of the system.

It represents a **single user dispute / complaint case** and acts as the anchor for:
- documents
- AI extraction runs
- decisioning
- reporting

Every downstream process links back to `cases.id`.

---

## Key Concepts

A case contains:
- user-provided narrative
- claim details (amount, type, institution)
- lifecycle status
- AI-derived outputs (eligibility, strength)

---

## Core Fields

### Identity
- `id` — unique case identifier
- `user_id` — owner of the case
- `owner_user_id` — current owner (for collaboration)
- `creator_user_id` — who created the case

---

### Claim Details
- `claim_type` — type of dispute
- `claim_amount` — monetary value
- `claim_currency` — currency of claim
- `institution_name` — financial institution involved
- `jurisdiction` — country / regulatory context

---

### Timeline
- `incident_date` — when issue occurred
- `incident_datetime` — more precise timestamp
- `created_at`
- `updated_at`

---

### Narrative
- `case_summary` — short structured summary
- `primary_narrative` — full user narrative

---

### Status & Lifecycle
- `status` — general status
- `case_status` — more detailed lifecycle state

---

### AI Outputs
- `eligibility_status` — eligibility result
- `strength_score` — textual score
- `strength_score_value` — numeric score

---

### Privacy / Compliance
- `is_anonymous`
- `anonymization_requested`
- `anonymization_completed_at`
- `data_retention_policy`

---

### System / Internal
- `router_session_id` — session tracking
- `case_key` — external or internal reference key

---

## How It Is Used

The `cases` table is:

1. Created during intake
2. Enriched by:
   - extraction runs
   - decision runs
3. Referenced by:
   - documents
   - reports
   - analytics

---

## Important Design Notes

- This table mixes:
  - user input
  - system metadata
  - AI outputs

- AI outputs should be treated as:
  → derived, not source-of-truth

- Lifecycle transitions should be controlled via:
  → Edge Functions (not manual updates)

---

## Risks / Things to Watch

- Overloading this table with too many responsibilities
- Confusion between:
  - `status` vs `case_status`
- Storing AI outputs directly without versioning