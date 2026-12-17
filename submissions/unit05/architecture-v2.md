# Lab 5 — Architecture Review

## Deployment
OWASP Juice Shop v20.0.0 runs locally in the Docker container
`juice`. Host address `127.0.0.1:3000` maps to container port 3000.

## Architecture diagram
![Juice Shop architecture](architecture-v2.png)

## Components and data flows
- User/browser sends HTTP requests, including credentials,
  basket IDs, and bearer tokens, to the Node.js/Express application.
- The application returns pages, JSON responses, and authentication tokens.
- The application uses Sequelize to query and update SQLite.
- SQLite returns records such as users, products, and baskets.

## Trust boundary
The browser is outside the Docker container boundary.
Requests crossing into the application require server-side validation.
The application and SQLite database are inside the container.

## Storage
The database file is `/juice-shop/data/juiceshop.sqlite`.
Docker inspection returned no configured volumes or bind mounts.
The database therefore resides in the container's writable layer.

## Confirmed security finding
An authenticated user could retrieve another user's basket by changing
the basket ID. Bob's token requested `/rest/basket/6` and received
HTTP 200 with basket 6's contents.

The basket handler queries by basket ID without checking ownership.
JWT authentication establishes identity but does not enforce basket ownership.

See [the threat register](threat-register.md) for the proposed mitigation
and validation plan. No mitigation has been implemented.

## Assessment limits
Testing included manual basket-access checks and ZAP passive analysis.
Cross-user basket modification was not tested.
ZAP alerts require validation and are not proof of successful exploitation.

## Diagram-to-threat mapping

This table connects the diagram's existing flows and components
to the threat IDs in [the threat register](threat-register.md).

| Diagram flow or component | Related threats | Security concern |
|---|---|---|
| Browser → application: HTTP requests | T-02, T-03, T-05, T-06 | Invalid tokens, unauthorized basket changes, excessive requests, and unauthorized privileged operations |
| Application → browser: HTTP responses | T-01 | Returning another user's basket data |
| Application → SQLite: queries and updates | T-01, T-03 | Reading or modifying basket records without enforcing ownership |
| SQLite → application: query results | T-01 | Retrieved basket records must only be returned to their authorized owner |
| Application: request handling and audit events | T-04 | Actions may lack sufficient audit records to establish who performed them |

T-01 is confirmed by manual testing. T-02 through T-06 remain
threat hypotheses requiring validation.

The original architecture-v2.png is retained above. The
[Threat Dragon diagram](models/threat-dragon-unit05.png)
labels flows F1–F4 with their related threat IDs.
The table also maps the application's audit concern to T-04.

## Repository review control — I2

The GitHub repository is governed separately from the runtime
architecture shown above. The active `main-requires-review` ruleset
targets `main` with an empty bypass list and requires independent
approval before merging.

PR #2 was blocked because review requirements were unmet.
PR #2 successfully merged into main after independent approval on
December 14, 2026 (merge commit d362132). Both merge blocking and
a successful approved merge have been observed. Direct-push
rejection remains untested.

See [I2 configuration and test evidence](invariants.md).

## Native threat models and analysis

- [Threat Dragon model](models/threat-dragon-unit05.json)
- [Threat Dragon diagram](models/threat-dragon-unit05.png)
- [Threagile model](models/threagile-unit05.yaml)
- [Threagile results and interpretation](models/threagile-analysis.md)
- [Model scope and assumptions](models/model-notes.md)

The Threat Dragon model was opened in the web application,
and its diagram and six threat entries were checked.
T-01 is confirmed by manual testing; T-02 through T-06
remain hypotheses requiring validation. Automated findings
are candidates for investigation, not confirmed exploits.

The trap in Unit 14 is:
Group of answer choices

Injecting too severe a compromise

Reaching restoration quickly by skipping preservation

Choosing the wrong severity

Omitting the timeline
