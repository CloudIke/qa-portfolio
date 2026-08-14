# Cross-System Patient Identity Failure
`Severity: High` `Status: Root cause identified` `Scope: All mobile prescription submissions`

**TL;DR:** A broken data handoff between the mobile app and inventory system caused every prescription to be recorded under "undefined undefined" instead of the real patient, corrupting both fulfillment records and financial invoices at the source.

## Environment
- **App Version/Build:** Not recorded
- **Device:** Samsung Galaxy A06
- **OS:** Android (specific version not recorded)
- **Test Environment:** Staging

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

Tested each stage of the flow separately (mobile app, inventory, invoice) to isolate where the corrupted value first appeared. The data was already broken when it hit inventory - before inventory displayed anything.

This ruled out a UI display bug and confirmed the payload sent from mobile to inventory was the source. That distinction changed which team owned the fix: not a UI patch, a payload mapping fix.

## Recommendation

- Fix the payload mapping at the source (mobile-to-inventory handoff)
- Add regression coverage for this handoff - it had none before this bug
- Audit existing production records for the same corrupted value before next release
