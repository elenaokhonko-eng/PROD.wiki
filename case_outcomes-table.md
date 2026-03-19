# case_outcomes table

## Purpose
The `case_outcomes` table stores the **actual resolved outcomes of cases**.

It represents the **real-world result** of a case after:
- resolution
- settlement
- escalation
- external decision (e.g. FIDReC, AFCA)

This is the system’s **ground truth layer** for measuring success and validating predictions.

---

## Key Concept

While:

- `case_decision_runs` = predicted / inferred outcomes  
- `public_decisions` = external precedent  

👉 `case_outcomes` = **what actually happened**

---

## Structure

### Identity
- `id`
- `case_id`

---

### Outcome Classification
- `outcome_type`

Examples:
- "resolved_internally"
- "escalated"
- "won"
- "lost"
- "partial_success"
- "withdrawn"

---

### Financial Outcome
- `amount_recovered`

Represents:
- compensation received
- refunds
- settlement amount

---

### Timing
- `outcome_date`

Used for:
- lifecycle tracking
- performance metrics
- duration analysis

---

### Additional Context
- `notes`

Free-text explanation such as:
- settlement conditions
- negotiation details
- partial recovery explanation

---

### Metadata
- `created_at`

---

## How It Is Used

### 1. Performance Measurement
Compare:

- predicted outcome vs actual outcome
- expected compensation vs actual recovery

---

### 2. Model Evaluation (VERY IMPORTANT)

This table enables:

- accuracy tracking
- bias detection
- continuous improvement

Example:
→ “We predicted strong case, but outcome was lost”

---

### 3. User Value Tracking

- total money recovered
- success rates
- resolution timelines

---

### 4. Product Analytics

Feeds:
- dashboards
- ROI metrics
- investor reporting
- governance scoring (Lemonade Index)

---

## Relationship to Other Tables

- `cases` → parent entity  
- `case_decision_runs` → predicted outcome  
- `public_decisions` → comparable precedent  

---

## Design Significance

This table is critical for:

- **closing the feedback loop**
- **training better decision systems**
- **proving product value**
- **building trust with users and regulators**

Without this:
→ system cannot learn  

With this:
→ system becomes **self-improving**

---

## Important Pattern

- One case can have multiple outcomes (e.g. interim + final)
- Should support updates over time (append or versioned)
- Must be reliable and verified (not AI-generated)

---

## Risks / Things to Watch

- inconsistent outcome_type values
- missing financial data
- delayed updates after resolution
- mixing predicted vs actual outcomes