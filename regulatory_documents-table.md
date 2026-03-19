# regulatory_documents table

## Purpose
The `regulatory_documents` table stores regulatory and policy source documents used by the system as reference material.

It acts as a structured knowledge base for:
- laws
- guidance
- regulator publications
- industry codes
- duty frameworks

This table supports rule-aware reasoning and retrieval.

---

## Key Concept

A dispute case is not judged only against facts.

It is also evaluated against:
- legal definitions
- regulatory duties
- conduct obligations
- loss-sharing rules
- industry expectations

This table stores those source materials in a form the system can search and use.

---

## Core Fields

### Identity
- `id`
- `document_key` — stable logical key for the regulatory document

---

### Source Metadata
- `source`
- `regulator`
- `jurisdiction`

---

### Document Identity
- `document_title`
- `version`
- `issue_date`
- `effective_date`

---

### Structured Regulatory Content
- `definitions`
- `duties_fi`
- `duties_telco`
- `loss_sharing_rules`

These fields suggest the document is not just stored raw, but partially normalized into key legal / operational sections.

---

### Raw / Searchable Content
- `raw_json` — structured original representation
- `full_text` — searchable text representation
- `embedding` — vector representation for semantic retrieval

---

### Metadata
- `created_at`
- `updated_at`

---

## How It Is Used

Regulatory documents are used for:

1. retrieval of relevant clauses
2. rule-aware case analysis
3. report generation with legal grounding
4. mapping evidence to obligations / duties

---

## Relationship to Other Tables

This table is conceptually linked to:

- `public_decisions`
- `regulatory_clauses` (if present)
- decisioning tables / rule engines
- retrieval systems using embeddings

It is part of the external knowledge layer, not the per-case operational workflow.

---

## Design Significance

This table enables:

- **regulation-aware AI**
- **retrieval-augmented reasoning**
- **grounded clause referencing**
- **jurisdiction-specific logic**

This is strategically important because it turns the product from:
→ case management  
into  
→ case intelligence under a rules framework  

---

## Important Pattern

Treat these documents as:

- curated source material
- version-sensitive
- jurisdiction-sensitive
- regulator-sensitive

Always preserve provenance and effective dates.

---

## Risks / Things to Watch

- outdated regulatory versions
- mixing jurisdictions
- weak normalization of duties / definitions
- embedding drift when texts are updated
- poor traceability to the exact source document version