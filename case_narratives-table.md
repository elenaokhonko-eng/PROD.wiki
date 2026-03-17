# case_narratives table

## Purpose
The `case_narratives` table stores **structured narrative outputs** related to a case.

Unlike `cases.primary_narrative`, this table supports:
- multiple versions
- multiple sources
- multiple processing stages

This makes it the **canonical place for narrative evolution**.

---

## Key Concept

A single case can have **many narratives**, generated at different stages:

- initial user input
- refined summaries
- AI-generated structured narratives
- outputs tied to extraction or decision runs

---

## Core Fields

### Identity
- `id` — unique narrative identifier
- `case_id` — reference to the parent case

---

### Narrative Content
- `narrative_type` — type of narrative (e.g. intake, summary, AI_refined)
- `title` — optional label
- `text_content` — full narrative text

---

### Source Tracking
- `source_ref` — origin of the narrative (e.g. user, AI, system)

---

### Versioning
- `version` — version number of the narrative

---

### Pipeline Links
These fields connect narratives to processing stages:

- `intake_id` — intake process reference
- `extract_run_id` — extraction pipeline reference
- `decision_run_id` — decision pipeline reference

---

### Metadata
- `language`
- `audience`
- `created_at`

---

## How It Is Used

Narratives are:

1. Created during intake (user input)
2. Refined during extraction
3. Rewritten or summarized during decisioning
4. Used in:
   - reports
   - escalation packs
   - audit trails

---

## Design Significance

This table enables:

- **traceability** of narrative changes
- **multi-step AI processing**
- **version control for text outputs**

It is critical for:
→ reproducibility  
→ auditability  
→ regulatory defensibility  

---

## Relationship to `cases`

- `cases.primary_narrative` = current / simplified view
- `case_narratives` = full history and structured evolution

---

## Risks / Things to Watch

- Not enforcing clear `narrative_type` values
- Overwriting instead of versioning
- Losing linkage to extract/decision runs