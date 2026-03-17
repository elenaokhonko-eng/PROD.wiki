# case_documents_enriched view

## Purpose
The `case_documents_enriched` view provides a unified, denormalised representation of document intelligence.

It combines:

- extraction outputs
- verification results

into a single, queryable structure.

This simplifies downstream usage by avoiding complex joins.

---

## Key Concept

Instead of querying multiple tables:

- `case_document_extractions`
- `case_document_verifications`

this view presents a **single enriched record per document/content**.

---

## What It Contains

### Extraction Data
- `extraction_id`
- `extracted_text`
- `extracted_json`
- `extraction_confidence`
- `extraction_created_at`

---

### Verification Data
- `declared_document_type`
- `predicted_document_type`
- `verification_confidence`
- `verification_decision`
- `verification_reason`
- `verification_spans`
- `verified_at`

---

### Linkage
- `case_id`
- `document_id`
- `content_id`

---

## How It Is Built

This view likely joins:

- `case_document_extractions`
- `case_document_verifications`

on:
- `document_id`
- `content_id`
- possibly `case_id`

---

## How It Is Used

This view is used for:

### 1. UI / Frontend
- displaying document insights
- showing classification + extracted data together

---

### 2. Decision Engines
- evaluating evidence strength
- filtering valid documents
- feeding escalation logic

---

### 3. Reporting
- generating summaries
- building evidence tables
- exporting structured outputs

---

## Design Significance

This view enables:

- **simplified data access**
- **faster queries**
- **clean API responses**
- **reduced application complexity**

Without this:
→ every consumer must manually join multiple tables  

---

## Important Pattern

This is a **read model (projection)**.

Rules:

- do NOT write into this view
- always derive from source tables
- keep logic consistent and deterministic

---

## Risks / Things to Watch

- duplication if multiple extractions per document
- mismatch between extraction and verification versions
- stale joins if content versions change
- unclear “latest” record selection logic

---

## Recommendation

Ensure the view enforces:

- latest extraction per document/content
- latest verification per document/content

Example strategies:
- max(created_at)
- version flags
- ranking window functions

---

## Big Picture

This is part of your:

→ **AI Read Layer**

Pipeline becomes:

raw → parsed → chunked → extracted → verified → **enriched (this view)** → decisions