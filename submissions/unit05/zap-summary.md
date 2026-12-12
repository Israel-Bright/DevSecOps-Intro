# Lab 5 — ZAP Passive Analysis

## Scope and method
OWASP ZAP 2.17.1 was used to observe browser traffic to the local
Juice Shop deployment at http://localhost:3000.

Testing used manual browsing and passive analysis.
No active scan was performed.

## Results
The report lists nine alert types:
- 1 High
- 4 Medium
- 3 Low
- 1 Informational

These counts represent alert types, not nine confirmed exploits.

Alerts included vulnerable JavaScript, missing Content Security Policy,
cross-domain configuration, and missing security headers.
Each alert requires validation against its affected endpoint.

## Relationship to the basket finding
The unauthorized basket-access finding was confirmed through separate
manual testing. Bob received another user's basket with HTTP 200.

The missing-token request returned HTTP 401. This demonstrates that
authentication was required, but basket ownership was not enforced.

## Limitations
Passive analysis does not establish that an alert is exploitable.
No mitigations were implemented or retested during this assessment.

## Evidence
[ZAP HTML report](2026-12-09-ZAP-Report-localhost.html)

[Basket test evidence](threat-register.md#basket-access-test-evidence)
