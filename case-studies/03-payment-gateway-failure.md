# Payment Gateway Fails to Load After App Update
`Severity: Critical` `Status: Confirmed regression` `Scope: All users, all payment methods, Android app`

**TL;DR:** After an app update, tapping Pay Now or Pay Later loads a blank white screen instead of the payment gateway. No payment method selection is ever reached. Confirmed consistent across repeated attempts and app restarts, for both new and existing users.

## Environment
- **App Version/Build:** 9.0.17
- **Device:** Tecno Spark 40
- **OS:** Android 15
- **Test Environment:** Production (tester build, not yet public-facing)

## Steps to Reproduce

| Step | Action | Expected | Actual |
|------|--------|----------|--------|
| 1 | Tap "Pay Now" or "Pay Later" on checkout | Payment gateway loads with payment method options | Blank white screen loads instead |
| 2 | Attempt to recover (retry, close and reopen app) | Gateway loads on retry | Same blank screen every time |
| 3 | Test across new and existing user accounts | Behavior consistent or isolated to one account type | Occurs for both new and existing users |

## Business Impact

- **Pre-launch catch, high-stakes scope** - the app is live in Production but limited to testers, no public users yet. If unresolved, this would have blocked every payment for every real user the moment the app opened to the public.
- **Regression, caught before public exposure** - this did not exist before the latest app update. The update introduced the change, and it reached the Production tester build before being caught upstream, this defect was identified and flagged in QA testing before the app opened to public users.

## What I Did

Tested Pay Now and Pay Later after the app update, confirmed the gateway never loaded for either option. Retried through app restarts and re-attempts to rule out a one-off failure, and tested across new and existing accounts to rule out an account-specific cause. Result was consistent every time.

## Recommendation

- Treat as release-blocking, this defect alone should have held the update from shipping
- Investigate what changed in the update that broke the gateway load step
- Add this exact flow (tap Pay Now/Pay Later through to gateway load) as a required regression check before any future release
