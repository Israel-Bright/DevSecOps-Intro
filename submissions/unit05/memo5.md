# Memo 5 — Threat Assessment and Secure Architecture

**Author:** Israel Imhomoh  
**System:** Local Docker deployment of OWASP Juice Shop  
**Date:** December 13, 2026

## Different purposes
OWASP SAMM places Threat Assessment and Secure Architecture within
the Design business function. Threat Assessment identifies risks,
possible attacks, and their consequences. Secure Architecture
focuses on security principles, component choices, and design
patterns that help prevent those attacks.

These practices complement each other. Threat assessment identifies
specific ways a system could be abused. Secure architecture turns
security requirements into consistent controls and enforcement points.

## Threat assessment example: unauthorized basket access
My basket tests demonstrated a concrete authorization failure.
Bob could access his own basket at `/rest/basket/7`, but requesting
`/rest/basket/6` with Bob's authentication also returned HTTP 200.
The response contained basket 6, UserId 24, and product data.
A request without an authorization token returned HTTP 401.

This distinction matters: the endpoint required authentication,
but authentication did not prevent access to another user's basket.
The finding is recorded as T-01, Information Disclosure.

An architecture review that only checked whether JWT authentication
was present could miss this attack. Threat assessment prompted a
specific abuse case: an authenticated user changes a resource ID.
The negative test exposed the difference between identifying a user
and authorizing access to a particular resource.

## Secure architecture example: consistent ownership enforcement
Secure architecture asks where basket ownership must be enforced
and how to make that enforcement consistent across operations.
The proposed design requires server-side authorization before
reading or modifying basket records. The resource owner must match
the authenticated user, and unauthorized requests must fail without
returning private data or changing state.

A threat assessment focused only on the demonstrated GET request
could lead to a narrow repair of that handler. Architecture analysis
can reveal the broader design gap: add, update, delete, and checkout
operations also need consistent ownership checks. A shared
authorization mechanism can reduce the chance that one route omits
the control.

This is a proposed design improvement. Cross-user basket modification
has not been tested, and no ownership mitigation has been implemented.

## Evidence, invariants, and validation
The architecture diagram documents the browser, Node.js/Express
application, SQLite database, and Docker boundary. The accompanying
mapping links its flows and components to the threat register.

The invariants describe required properties and distinguish observed
behavior from planned tests. The ownership invariant is currently
violated by the confirmed read-access finding.

After implementing an ownership check, validation should confirm
that an owner can access their basket, another user receives a denial,
and requests without a token remain rejected. Mutation tests must
also compare the owner's basket before and after the attempted change.

For invariant I2, I configured the active `main-requires-review`
ruleset to protect `main`, require an independent approving review,
and require approval of the latest reviewable push. PR #2 displayed
“Review required” and “Merging is blocked,” demonstrating merge
blocking when review requirements were unmet. PR #2 then successfully
merged into main after independent approval on December 14, 2026
(merge commit d362132), confirming the positive merge test.
Direct-push rejection remains untested. Supporting evidence is
linked in [invariants.md](invariants.md).

ZAP passive analysis provides additional observations for investigation.
Its alerts are not proof of exploitation and do not replace the
manual authorization tests.

## Peer review and remaining work
Reviewer thompmic recommended connecting diagram flows to threat IDs
and expanding the cross-user modification test plan. I addressed these
through a mapping table and a plan containing positive and negative
tests, expected outcomes, and before-and-after state checks.

These documentation changes improve traceability and planned test coverage.
They do not establish that the application is secure. The remaining
work includes implementing and validating mitigations and investigating
the unconfirmed threats.

## References
- OWASP SAMM — Threat Assessment:
  https://owaspsamm.org/model/design/threat-assessment/
- OWASP SAMM — Architecture Design:
  https://owaspsamm.org/model/design/secure-architecture/stream-a/
- - Local evidence: architecture-v2.md, threat-register.md, invariants.md, zap-summary.md, peer-review-received.md, and [dispositions.md](dispositions.md).
