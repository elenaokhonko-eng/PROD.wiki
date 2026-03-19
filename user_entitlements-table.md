# user_entitlements table

## Purpose
The `user_entitlements` table defines what a user is generally allowed to access across the product.

It is the **user-level entitlement layer**, which can then be refined or overridden by `case_entitlements`.

This table is used for:
- base plan assignment
- feature access defaults
- account-level capability control

---

## Key Concept

Entitlements can exist at two levels:

1. **User level** → general access across the account
2. **Case level** → per-case override or purchased upgrade

`user_entitlements` provides the default capability set for a user.

---

## Core Fields

### Identity
- `user_id`

---

### Plan
- `plan` — base plan assigned to the user

Examples:
- `free`
- `self_serve_report`
- `escalation_pack`
- future team/admin plans

---

### Feature Control
- `features` — JSON of allowed features and flags

Examples:
- allow_case_creation
- allow_extraction
- allow_decisioning
- allow_report_generation
- allow_escalation_pack

---

### Metadata
- `created_at`
- `updated_at`

---

## How It Is Used

This table is used to determine a user’s default access before checking case-specific overrides.

Typical logic:

1. load user entitlement
2. check if case-specific entitlement exists
3. derive effective entitlement

---

## Relationship to Other Tables

- `user_entitlements` → account-level defaults
- `case_entitlements` → case-level overrides
- `cases` → entity affected by effective entitlements

Often consumed through:
- entitlement RPCs
- Edge Functions
- feature gating logic

---

## Design Significance

This table enables:

- **account-level access control**
- **default tier behavior**
- **clean separation of user-level vs case-level rights**
- **scalable monetisation logic**

This is important because not all upgrades need to be global.

---

## Important Pattern

Do not hardcode feature access in the frontend.

Always derive access from:
1. `user_entitlements`
2. `case_entitlements` if present

That keeps entitlement logic:
→ consistent  
→ auditable  
→ enforceable server-side  

---

## Risks / Things to Watch

- inconsistent `features` schema
- mismatch between user-level and case-level logic
- relying on UI checks instead of backend enforcement
- unclear precedence rules between user and case entitlements