# case_intake table

## Purpose
The `case_intake` table stores the structured intake record for a case.

It represents the information gathered during the intake flow before or alongside deeper extraction and decision pipelines.

This table is important because it preserves:
- what the user provided
- how the intake was structured
- whether the user confirmed the intake content

---

## Key Concept

A case may go through one or more intake passes.

The intake record captures:
- raw or semi-structured narrative text
- structured answers
- intake version
- user confirmation state

This makes it the system’s main record of **captured intake input**.

---

## Core Fields

### Identity
- `id` — unique intake identifier
- `case_id` — parent case

---

### Narrative / Source
- `narrative_text` — intake narrative content
- `source` — where the intake came from

---

### Intake Structure
- `intake_type` — type of intake flow
- `answers_json` — structured question/answer payload

---

### Metadata
- `created_at`
- `version`
- `language`
- `timezone`

---

### User Confirmation
- `is_user_confirmed` — whether the user confirmed the intake content

---

## How It Is Used

The intake record is:

1. Created during the intake flow
2. Used to preserve user-provided answers
3. Used as input for:
   - case narrative generation
   - extraction pipelines
   - decision pipelines

---

## Relationship to Other Tables

- `cases` = overall case record
- `case_intake` = intake-stage structured input
- `case_narratives` = evolving narrative outputs derived from intake and later processing

---

## Design Significance

This table is critical for:

- preserving intake provenance
- separating raw intake from later AI-derived outputs
- supporting confirmation workflows

It helps answer:
→ What did the user actually provide?  
→ Was it confirmed?  
→ Which version of intake drove later processing?

---

## Risks / Things to Watch

- unclear `intake_type` definitions
- missing version discipline
- weak validation of `answers_json`
- treating intake content as final truth without confirmation