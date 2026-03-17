# case_events table

## Purpose
The `case_events` table stores a **structured timeline of events** related to a case.

It represents what actually happened:
- transactions
- communications
- actions
- incidents

This is a key bridge between:
→ narrative (text)
→ evidence (documents)
→ decisioning (AI)

---

## Key Concept

A case is not just a story — it is a **sequence of events**.

This table converts:
- unstructured narrative
- extracted document data

into:
→ structured, time-ordered events

---

## Core Fields

### Identity
- `id` — unique event identifier
- `case_id` — parent case

---

### Event Definition
- `event_type` — type of event (transaction, call, email, etc.)
- `description` — human-readable explanation

---

### Time
- `event_time` — when the event occurred
- `event_sequence` — ordering if timestamps are unclear

---

### Financial Data
- `amount`
- `currency`

---

### Actors
- `actor` — who performed the action

---

### References
- `reference` — transaction ID / external reference
- `source_ref` — origin of this event (document, AI, user)

---

### Metadata
- `created_at`
- `source` — ingestion source
- `confidence` — AI confidence score (if extracted)

---

## How It Is Used

Events are:

1. Derived from:
   - user narratives
   - uploaded documents
   - extraction pipelines

2. Used for:
   - decision logic
   - fraud pattern detection
   - timeline reconstruction
   - reporting

---

## Relationship to Other Tables

- `case_narratives` → provides raw story
- `case_documents` → provides evidence
- `case_events` → provides structured timeline

This is the **normalization layer** between text and decisions.

---

## Design Significance

This table enables:

- **timeline-based reasoning**
- **evidence-backed decisions**
- **explainable outputs**

Without this table, the system would rely on:
→ unstructured text (high risk)

With it:
→ structured, auditable logic

---

## Risks / Things to Watch

- inconsistent `event_type` definitions
- missing or unreliable timestamps
- duplicate events from multiple sources
- low-quality AI extraction without confidence handling