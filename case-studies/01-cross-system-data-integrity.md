# Cross-System Patient Identity Failure
`Severity: High` `Status: Root cause identified` `Scope: All mobile prescription submissions`

**TL;DR:** A broken data handoff between the mobile app and inventory system caused every prescription to be recorded under "undefined undefined" instead of the real patient, corrupting both fulfillment records and financial invoices at the source.

## Steps to Reproduce

| Step | Action | Expected | Actual |
|------|--------|----------|--------|
| 1 | Submit prescription request via mobile app | Patient name passed to inventory | Field arrives as "undefined undefined" |
| 2 | Check prescription list in inventory | Real patient name displayed | "undefined undefined" displayed |
| 3 | Generate invoice for that prescription | Invoice tied to real patient | Invoice recorded under "undefined undefined" |

## Business Impact

- **Fulfillment risk** - pharmacy staff cannot match a prescription to the correct patient by name.
- **Financial/audit risk** - revenue-per-patient reporting and audit trail accuracy break, since sales are attributed to a non-existent patient.

## Root Cause Analysis

Reproduced end-to-end (mobile to inventory to invoice) and confirmed the value was already broken at the first handoff point - the API payload from mobile to inventory - not introduced later in the inventory UI. This ruled out a display bug and reframed the fix from a UI patch to a payload/mapping fix, changing which team needed to own it.

## Recommendation

Fix the payload mapping at the source, add regression coverage on this handoff (previously untested), and audit existing production records for the same corrupted value before next release.
