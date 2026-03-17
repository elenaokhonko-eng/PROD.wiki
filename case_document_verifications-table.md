# case_document_verifications table

## Purpose
The `case_document_verifications` table stores the results of verifying a document’s type and credibility.

It checks whether an uploaded document matches what it is supposed to be, for example:
- bank statement
- email
- receipt
- letter
- screenshot

This helps prevent weak or misclassified evidence from flowing into downstream pipelines.

---

## Key Concept

A user may label a document one way, but the system may infer something different.

This table compares:
- declared document type
- predicted document type

and records:
- confidence
- decision
- reason
- supporting evidence spans

---

## Core Fields

### Identity
- `id`
- `document_id`
- `content_id` — verification tied to a specific parsed content version

---

### Type Comparison
- `declared_document_type` — what the user/system said it was
- `predicted_document_type` — what the model inferred

---

### Verification Result
- `decision` — final decision (accepted, rejected, needs review, etc.)
- `reason` — explanation for the decision
- `confidence` — confidence score

---

### Evidence Support
- `evidence_spans` — JSON references to supporting text/locations

This is important for:
→ explainability  
→ auditability  

---

### Processing Metadata
- `model`
- `prompt_version`
- `verified_at`

---

## How It Is Used

Verification records are used to:

1. improve document classification
2. decide whether a document should proceed into extraction
3. support review workflows
4. surface confidence and reasons to operators

---

## Relationship to Other Tables

- `case_documents` → original uploaded file
- `case_documents_content` → parsed text/content
- `case_document_verifications` → type/credibility judgment

This is a trust-control layer before deeper AI use.

---

## Design Significance

This table enables:

- **document trust assessment**
- **stronger evidence quality control**
- **reduced downstream noise**
- **better explainability for evidence selection**

Without verification:
→ extraction may run on poor or irrelevant files  

---

## Important Pattern

Verification should be tied to:
- the specific document
- the specific parsed content version
- the model/prompt used

This preserves:
→ reproducibility  
→ auditability  
→ comparability over time  

---

## Risks / Things to Watch

- weak `decision` taxonomy
- missing evidence spans
- high-confidence wrong classifications
- not re-verifying when content parsing changes