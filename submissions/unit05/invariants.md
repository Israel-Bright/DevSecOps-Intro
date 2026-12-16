# Lab 5 — Security Invariants

These are required security properties, not claims that every control
currently works. Tests marked planned have not been performed.

## I1 — Users can access only their own baskets
- Enforcement point: Basket handlers, before reading or changing data.
- Required control: Match the basket owner to the authenticated user.
- Failure behavior: Return 403 or 404 without exposing basket contents.
- Positive test: A user requests their own basket and receives 200.
- Negative test: Bob requests Alice's basket and receives no basket data.
- Current evidence: Bob requested basket 6 and received 200 with its contents.
- Status: Violated; ownership mitigation not implemented.

## I2 — Changes to main require independent review
- Enforcement point: Active GitHub ruleset `main-requires-review`, targeting `main`, with an empty bypass list.
- Required control: Require a pull request and one approving review from a reviewer with write access. Dismiss stale approvals and require approval of the latest reviewable push by someone other than the last pusher.
- Failure behavior: Block direct pushes and merges that do not satisfy the review requirements.
- Positive test observed: PR #2 merged into main after independent approval from a reviewer with write access on December 14, 2026 (merge commit d362132).
- Negative test observed: PR #2 displayed "Review required" and "Merging is blocked"; the merge button was disabled.
- Current evidence: [Blocked merge screenshot](main-review-blocked.png), captured December 11, 2026.
- Ruleset configuration:
  - [Active ruleset and empty bypass list](main-ruleset-active.png)
  - [Main branch target and protections](main-ruleset-target.png)
  - [Required approval settings](main-ruleset-review.png)
- Status: Ruleset configured; both merge blocking and a successful approved merge observed. Direct-push rejection remains untested.
- Successful merge evidence: [Merged PR #2](https://github.com/Israel-Bright/DevSecOps-Intro/pull/2).

## I3 — Protected basket requests require valid authentication
- Enforcement point: Express authentication middleware.
- Required control: Validate the bearer token before invoking the handler.
- Failure behavior: Return 401 without basket data.
- Positive test: A valid token can request its owner's basket.
- Negative tests: Omit the token; submit an invalid or expired token.
- Current evidence: A request without an Authorization header returned 401.
  Valid authenticated requests returned 200.
- Status: Missing-token rejection observed; invalid and expired token
  tests remain planned.

## I4 — Basket changes require ownership and valid input
- Enforcement point: Basket mutation handlers before database updates.
- Required control: Check ownership, product validity, and permitted quantities.
- Failure behavior: Reject the request without changing stored data.
- Positive test: An owner adds an available product with a valid quantity.
- Negative tests: Try another user's basket ID, a negative quantity,
  and a nonexistent product; compare database state before and after.
- Current evidence: Adding product 1 to basket 6 with quantity 1 returned 200.
- Status: Normal operation observed; negative tests and mutation
  authorization review remain planned.

## I5 — The local lab service is exposed only on loopback
- Enforcement point: Docker host-port binding.
- Required control: Bind host port 3000 to 127.0.0.1.
- Failure behavior: Connections through the host's external interfaces
  cannot reach the service.
- Positive test: Open http://localhost:3000 on the host.
- Negative test: Attempt access from another device using the host's LAN IP.
- Current evidence: Docker displayed 127.0.0.1:3000 mapped to container
  port 3000, and local browser access worked.
- Status: Binding verified; remote-access negative test not performed.
