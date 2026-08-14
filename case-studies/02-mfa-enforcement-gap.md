# Missing MFA Enforcement for System Admins
`Severity: High` `Status: Escalated, deferred to v2` `Scope: System admin login, and no MFA enforcement setting for any user`

**TL;DR:** System admin accounts could log in without any MFA prompt, and there was no setting available for an admin to require MFA for other users either. Flagged as a security gap and escalated through Jira before release.

## Environment
- **App Version/Build:** LMS v1
- **Platform:** Web-based
- **OS:** Windows
- **Browser:** Not recorded
- **Test Environment:** Staging

## Steps to Reproduce

| Step | Action | Expected | Actual |
|------|--------|----------|--------|
| 1 | Log in with a system admin account | MFA prompt required before access granted | No MFA prompt appeared, access granted immediately |
| 2 | Check admin settings for an MFA enforcement option | Admin can require MFA for all users company-wide | No such setting exists |

## Business Impact

- **Account takeover risk** - the highest-privilege account type in the system had no second verification layer, the exact account type where a compromise does the most damage.
- **No compensating control** - since there was also no setting to enforce MFA company-wide, there was no way to reduce this risk without a code change.

## What I Did

Identified the gap during MFA testing on NHIA LMS, raised a Jira ticket detailing the missing prompt and missing enforcement setting, and followed up directly with the development team to confirm intended scope.

## Resolution

Engineering confirmed MFA enforcement controls were scoped for a future release (v2), not the current one. This was a deliberate release decision made with the risk documented, not an unresolved defect.
