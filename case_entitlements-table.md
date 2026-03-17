# case_entitlements table

## Purpose
The `case_entitlements` table defines what a specific case is allowed to do based on the purchased or assigned plan.

It is the core mechanism for:
→ tier separation  
→ feature gating  
→ monetisation control  

---

## Key Concept

Entitlements are applied **per case**, not just per user.

This allows:
- different cases to have different plans
- upgrades on a per-case basis
- fine-grained control over functionality

---

## Core Fields

### Identity
- `case_id` — the case this entitlement applies to

---

### Plan
- `plan` — plan name (e.g. free, self_serve_report, escalation_pack)

---

### Feature Control
- `features` — JSON defining allowed capabilities

Examples:
- allow_extraction
- allow_decisioning
- allow_report_generation

---

### Lifecycle
- `purchased_at`
- `expires_at`

---

### Source Tracking
- `source` — where entitlement came from (purchase, admin, system)
- `purchase_ref` — reference to payment or transaction

---

### Metadata
- `created_at`
- `updated_at`

---

## How It Is Used

Entitlements are:

1. Checked before:
   - running Edge Functions
   - generating reports
   - performing decisioning

2. Used by:
   - RPC functions (e.g. get_effective_entitlement)
   - Edge Functions enforcing tier logic

---

## Relationship to Other Tables

- `cases` → base entity
- `case_entitlements` → controls capabilities of that case

Also interacts with:
- `user_entitlements` (if present)
- feature flags in Edge Functions

---

## Design Significance

This table enables:

- **strict tier separation**
- **prevention of capability leakage**
- **controlled upgrades**
- **per-case monetisation strategy**

This is critical for:
→ product integrity  
→ revenue protection  
→ compliance  

---

## Important Pattern

Always derive effective permissions via logic, e.g.:

- case-level entitlement
- fallback to user-level entitlement

Do NOT rely on:
→ hardcoded checks in frontend

---

## Risks / Things to Watch

- inconsistent `features` schema
- bypassing entitlement checks in Edge Functions
- expired entitlements not enforced
- mixing plan logic across multiple layers