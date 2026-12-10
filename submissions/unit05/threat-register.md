# Lab 5 — Threat Register
## T-01: Unauthorized basket access

| Field | Entry |
|---|---|
| ID | T-01 |
| Title | Another user’s basket can be read |
| STRIDE category | Information Disclosure |
| Component | Juice Shop — Node.js / Express |
| Threat | An authenticated user changes the basket ID in the request and retrieves another user’s basket. |
| Evidence | Bob’s token requested `/rest/basket/6` and received HTTP 200 with basket 6’s contents and `UserId: 24`. |
| Root cause | The handler queries by basket ID without checking ownership. JWT authentication alone does not enforce ownership. |
| Proposed mitigation | Require the basket’s owner to match the authenticated user before returning its contents. |
| Validation after fixing | Own basket → 200; another user’s basket → 403 or 404 without basket data; missing token → 401. |
| Status | **Confirmed; mitigation not implemented.** |

## Additional STRIDE threats

The following entries are threat hypotheses requiring validation.
They are not confirmed exploits. All mitigations are proposed.

| ID | STRIDE category | Threat and component | Evidence or gap | Proposed mitigation | Planned validation |
|---|---|---|---|---|---|
| T-02 | Spoofing | A forged or expired token could impersonate a user if token validation is incomplete. Component: authentication middleware. | JWT middleware is present; missing-token requests returned 401. Forged and expired tokens were not tested. | Enforce signature, expiration, and permitted algorithm checks. | Valid token succeeds; tampered and expired tokens return 401 without protected data. |
| T-03 | Tampering | A user could modify another user's basket by changing a basket or item identifier. Component: basket mutation handlers. | Cross-user reading was confirmed, but cross-user modification was not tested. | Check ownership on every mutation and validate product IDs and quantities. | Attempt a cross-user update; expect rejection and no change to either basket. |
| T-04 | Repudiation | A user could deny unauthorized basket activity if audit records cannot associate requests with identities and outcomes. Component: application logging. | Audit-log coverage and retention were not assessed. Disabled Sequelize SQL logging does not establish whether application audit logs exist. | Record authenticated user ID, action, resource ID, timestamp, and outcome without recording bearer tokens. | Perform allowed and denied requests; verify attributable audit events and absence of secrets. |
| T-05 | Denial of Service | Excessive requests could exhaust application or database resources. Components: Express application and SQLite. | Rate limits and resource limits were not assessed; no load test was performed. | Apply request limits, timeouts, input-size limits, and container resource limits. | Run a bounded local test and verify excess requests are limited while normal requests remain responsive. |
| T-06 | Elevation of Privilege | A normal user could invoke privileged functions if role checks are missing. Component: privileged routes. | ZAP observed routes under `/rest/admin`; their names alone do not prove that sensitive operations are exposed. Role enforcement was not reviewed. | Identify privileged operations and enforce server-side role checks with default denial. | Compare authorized administrator and ordinary-user requests to a confirmed privileged operation; reject the ordinary user without side effects. |

## Evidence interpretation

- T-01 is a confirmed information-disclosure finding.
- T-02 through T-06 are hypotheses, not demonstrated vulnerabilities.
- ZAP passive alerts are supporting observations requiring investigation.
- No proposed mitigation has been implemented or retested.

- ## Basket-access test evidence

| Test | Observed result | Screenshot |
|---|---|---|
| Bob accesses his own basket, `/rest/basket/7` | HTTP 200 | [Own basket](bob-own-basket-200.webp) |
| Bob accesses another user's basket, `/rest/basket/6` | HTTP 200 — ownership restriction failed | [Cross-user request](bob-access-alice-basket-200.webp) |
| Inspect the response returned to Bob | Basket ID 6, UserId 24, and product data returned | [Cross-user response](bob-access-alice-basket-response.webp) |
| Request `/rest/basket/6` without an authorization token | HTTP 401 — missing authorization header | [No-token request](basket-no-token-401.webp) |

These results show that the endpoint rejects requests without a token
but allows an authenticated user to read another user's basket.
The proposed ownership check has not been implemented or retested.

## Planned cross-user basket modification test — T-03 / I-4

Status: Planned; not performed.

Purpose: Check whether an authenticated user can modify another
user's basket. The confirmed read-access finding does not establish
that unauthorized modification is possible.

### Preparation
- Use Alice and Bob test accounts in the local Juice Shop deployment.
- Confirm each account's current basket ID.
- Record Alice's basket contents and quantities before testing.

### Positive test
As Bob, add a valid product to Bob's own basket.

Expected result: The request succeeds and only Bob's basket changes.

### Negative test
Repeat the same add-item request using Bob's authentication,
but replace the BasketId with Alice's basket ID.

Expected result: HTTP 403 or 404, with no change to Alice's basket.

### Verify the outcome
Using Alice's authenticated session, retrieve her basket again.
Compare its products and quantities with the recorded baseline.
A rejection response alone is insufficient: the basket must remain
unchanged.

### Evidence to capture
- Request method, endpoint, and payload.
- Response status and body.
- Alice's basket before and after the request.
- Redact authentication tokens from saved evidence.

No result is claimed until this test is executed.
