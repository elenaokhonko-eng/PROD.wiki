# case_document_extractions table

## Purpose
The `case_document_extractions` table stores structured information extracted from documents using AI.

It converts:
→ unstructured document content  
into  
→ structured, queryable data  

This is where evidence becomes **machine-understandable facts**.

---

## Key Concept

Documents contain valuable signals, but they are:

- messy
- inconsistent
- unstructured

Extraction transforms them into:

- entities (amounts, dates, parties)
- events (transactions, communications)
- claims (what happened)

---

## Core Fields

### Identity
- `id`
- `case_id`
- `document_id`
- `content_id` — ties extraction to a specific parsed version

---

### Extraction Definition
- `extraction_type` — what is being extracted (e.g. transactions, timeline, parties)
- `schema_version` — structure of expected output

---

### Output
- `extracted_json` — structured data (primary output)
- `extracted_text` — optional human-readable version

---

### Quality
- `confidence` — model confidence score
- `validation_status` — validated / pending / rejected
- `validation_notes`

---

### Evidence Linking
- `citations` — references back to chunks/pages

This is critical for:
→ explainability  
→ auditability  

---

### Processing Metadata
- `model`
- `prompt_version`
- `created_at`

---

## How It Is Used

Extractions feed:

- `case_events` (timeline building)
- `case_summary`
- decision engines
- regulatory mapping
- escalation packs

---

## Relationship to Other Tables

- `case_documents` → raw file
- `case_documents_content` → parsed content
- `case_document_chunks` → segmented content
- `case_document_extractions` → structured insights

This is the **intelligence layer on top of content**.

---

## Design Significance

This table enables:

- **AI-driven understanding of evidence**
- **automated timeline construction**
- **decision support systems**
- **structured outputs for reports**

Without this:
→ everything remains text, not usable data  

---

## Important Pattern

Always tie extraction to:

- `document_id`
- `content_id`
- `schema_version`

This ensures:
→ reproducibility  
→ version control  
→ auditability  

---

## Extraction Types (Examples)

- transaction extraction
- communication timeline
- contract terms
- scam indicators
- regulatory breaches

---

## Risks / Things to Watch

- schema drift across versions
- inconsistent `extraction_type`
- missing citations (reduces trust)
- over-reliance on low-confidence outputs