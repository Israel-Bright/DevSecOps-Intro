# Unit 05 — model scope and evidence notes

Prepared for Israel Imhomoh, 2026-12-14. These models reconstruct the documented local lab; they do not add new penetration-test evidence.

## Files and next steps

- `threat-dragon-unit05.json`: editable Threat Dragon v2 model. On December 15, 2026, I opened it in the Threat Dragon web application, checked the diagram layout and all six threat entries, and exported [the diagram](threat-dragon-unit05.png). This verifies the UI import and rendering; it does not validate the threat hypotheses or mitigation effectiveness.
- `threagile-unit05.yaml`: model-as-code for the same runtime. Use the analysis output and its limitations when updating the threat register.
- `model-validation.txt`: schema checks and internal-reference checks performed during preparation.

Upload the files together under `submissions/unit05/models/` using a new branch and pull request. PR #2 has already merged; additional files require a new reviewed PR under the existing ruleset. Do not overwrite the existing architecture or threat register without reviewing the differences.

## Observed deployment

Browser outside Docker -> local HTTP on 127.0.0.1:3000 -> Juice Shop v20.0.0 Node.js/Express in container `juice` -> embedded SQLite via Sequelize. The database path is `/juice-shop/data/juiceshop.sqlite`. Docker inspection showed no configured volume or bind mount. SQLite is not a separate network server.

The four explicit Threat Dragon flows are requests, responses, SQLite queries/updates and query results. Threagile uses two communication links with sent/received data to represent the same four directions. Its database link uses `local-file-access` to a `local-file-system` datastore representing the SQLite file, not a network SQL protocol. Sequelize and the SQLite library run inside the application process.

## Threats and evidence

| Register ID | STRIDE category | Status | Evidence or planned validation |
|---|---|---|---|
| T-01 | Information disclosure | Confirmed unauthorized read; unresolved | Bob's own basket 7 returned 200; Bob's request for basket 6 returned 200 and UserId 24/product data. See existing basket evidence. |
| T-02 | Spoofing | Hypothesis | Missing token 401 observed; forged/expired-token tests not run. |
| T-03 | Tampering | Hypothesis | Cross-user writes not tested. Plan owner success, non-owner denial, before/after state comparison. |
| T-04 | Repudiation | Hypothesis | Audit completeness and attribution not checked. |
| T-05 | Denial of service | Hypothesis | Rate/resource limits not tested. |
| T-06 | Elevation of privilege | Hypothesis | Privileged route access by normal/admin roles not tested. |

Severity ratings are analyst assessments. All Threat Dragon threats remain Open: proposed mitigations are not implemented or verified. Threagile rule IDs are separate from these six register IDs; do not automatically treat a similarly named rule as confirmation of a manual finding.

## Assumptions and exclusions

- CIA ratings, data quantities and unverified booleans (encryption, hardware type, redundancy and tenancy) are conservative model inputs, not measurements. In particular, `encryption: none` must not be cited as proof that disk encryption is absent.
- The token-authenticated HTTP link represents protected basket access. Public product and login routes are aggregated on the same link. `authorization: none` represents the demonstrated missing basket ownership enforcement, not a claim that every route lacks authorization.
- Tokens stored by the browser are a modeling assumption; no real token or password is included.
- The course Lab 2 template's optional proxy, webhook and mounted persistent volume were removed because they were not demonstrated in this deployment.
- GitHub governance is separate from the runtime diagram. Existing evidence shows active main ruleset, blocked merge before required approval, and successful approved PR #2 merge (`d362132`) on December 14. Direct-push rejection remains untested.
- Pipeline, image-registry and deployment identities have not been reconstructed here. Reconcile these with Units 2–4 before claiming a complete end-to-end architecture model. No Azure deployment is asserted.
- A generated risk report is a list of hypotheses based on model inputs; it does not demonstrate exploitation or mitigation effectiveness. No new attack traffic was sent.

## Sources and format checks

- User's supplied `Lab 5 – Juice Shop Architecture Review.json` (empty original diagram).
- User's architecture, basket evidence, peer review and ruleset screenshots from this conversation.
- Course Lab 2 template in `labs/lab2/threagile-model.yaml`, adapted to observed deployment.
- Official Threat Dragon example/schema: https://github.com/OWASP/threat-dragon/tree/8368466f62fa8d02964729669a11aedb8d76e735
- Official Threagile source/schema: https://github.com/Threagile/threagile/tree/74e323ed635f026ca85bd61b5082f0da053ba1b2

Both files passed JSON Schema validation against the retrieved official schemas. Threat Dragon cell identifiers, flow references and six attached threats were also checked. A successful schema check does not prove every runtime or diagram-rendering behavior.
