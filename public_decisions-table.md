# public_decisions table

## Purpose
The `public_decisions` table stores external published decisions that can be used as precedent, reference material, and regulatory intelligence.

It functions as a structured knowledge base of:
- dispute decisions
- rulings
- forum outcomes
- publicly available case reasoning

This table is not part of the live case workflow itself.  
It supports the system by providing external reference material.

---

## Key Concept

GuideBuoy does not only process a user’s own evidence.

It also needs a corpus of external decisions to support:
- benchmarking
- analogical reasoning
- issue mapping
- likely outcome analysis
- escalation support

This table is that corpus.

---

## Core Fields

### Identity / Source
- `id`
- `source_system`
- `source_url` — canonical source URL
- `source_url_raw`
- `source_host`
- `source_path`
- `source_doc_id`

---

### Jurisdiction / Forum
- `jurisdiction_code`
- `forum_name`
- `forum_type`

---

### Case Metadata
- `case_number`
- `domain`
- `case_type`
- `title`
- `language`

---

### Parties
- `claimant_role`
- `respondent_role`
- `respondent_entity_type`
- `respondent_name`
- `industry`
- `claimant_representation`

---

### Timing
- `published_at`
- `decision_at`
- `filed_at`
- `incident_at`

---

### Text / Structure
- `summary`
- `full_text`
- `sections`

---

### Legal / Analytical Content
- `issues`
- `keywords`
- `decision_summary_overview`
- `issue_findings`
- `decision_terms`
- `timeline`
- `authorities`
- `evidence`
- `control_findings`
- `signals`

---

### Outcome / Remedy
- `outcome`
- `outcome_favours`
- `orders`
- `amounts`
- `compensation_amount`
- `compensation_currency`
- `non_monetary_remedy`
- `costs_amount`
- `costs_currency`

---

### Search / ML
- `content_hash`
- `embedding_ref`
- `embedding`

---

### System Metadata
- `created_at`
- `updated_at`
- `inbox_id`

---

## How It Is Used

Public decisions are used for:

1. Precedent search
2. Similar-case retrieval
3. Outcome benchmarking
4. Regulatory / forum pattern analysis
5. Support for case decisioning and reporting

---

## Relationship to Other Tables

This table is conceptually linked to:

- `regulatory_clauses`
- decision engines
- retrieval / embedding systems
- report generation

It is usually **not directly part of the per-case transaction flow**.

Instead, it supports:
→ reasoning  
→ reference retrieval  
→ explainability  

---

## Design Significance

This table enables:

- **precedent-aware AI**
- **retrieval-augmented reasoning**
- **forum intelligence**
- **structured external case analysis**

This is a major strategic asset because it transforms the product from:
→ simple intake automation  
into  
→ knowledge-backed dispute intelligence  

---

## Important Pattern

This table should be treated as a curated external corpus.

Key rules:
- preserve source provenance
- avoid duplicate decision ingestion
- keep structured fields stable
- version enrichment carefully

---

## Risks / Things to Watch

- duplicate decisions under multiple URLs
- inconsistent issue taxonomy
- poor quality summaries
- missing source provenance
- embedding drift when text changes