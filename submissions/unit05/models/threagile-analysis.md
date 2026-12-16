# Threagile analysis — Unit 05

Prepared for Israel Imhomoh on December 14, 2026.

## Execution and results

The model was analyzed with Threagile source revision `74e323ed635f026ca85bd61b5082f0da053ba1b2`, built with Go 1.26.0. The run completed with exit code 0. No security test traffic was sent to Juice Shop.

The engine generated **12 risk instances**. `stats.json` reports 2 elevated, 9 medium and 1 low, all unchecked; zero high or critical. These are tool-defined categories, not CVSS scores. `risks.json` omits the severity field on the identity-propagation instance; the aggregate low count is taken from `stats.json`, not inferred from an absent field.

## Triage and evidence gaps

| Rule | Instances | Interpretation / next evidence |
|---|---:|---|
| container-baseimage-backdooring | 2 | Two instances arise from app and SQLite file being represented inside the same container. This does not mean two images are deployed or that any image is backdoored. Inspect image provenance/digest separately. |
| cross-site-request-forgery | 1 | Hypothesis; token-based request behavior and browser CSRF exposure need validation. No CSRF exploit performed. |
| cross-site-scripting | 1 | Untested hypothesis; no XSS payload or exploit was tested. |
| missing-authentication-second-factor | 1 | No MFA was modeled. Verify actual authentication options; weigh appropriateness for a local training lab. |
| missing-build-infrastructure | 1 | Scope gap: this runtime model omits pipeline and registry assets. Reconcile with Units 2–4; absence from model is not proof no pipeline exists. |
| missing-cloud-hardening | 1 | Applicability needs review: the actual deployment is local Docker, not an observed cloud service. |
| missing-hardening | 1 | Hypothesis from model configuration; inspect container/user/capabilities and source before concluding controls are absent. |
| missing-identity-propagation | 1 | The basket link intentionally models authorization as none for the confirmed missing owner check. Identity still arrives via a token. This coarse rule overlaps the authorization concern but does not independently prove the IDOR. |
| missing-vault | 1 | No vault is modeled. Inspect key/secret storage before making a deployed-control finding. |
| path-traversal | 1 | Hypothesis associated with the local file datastore abstraction. Verify file-path inputs and access controls; no path traversal performed. |
| unencrypted-communication | 1 | HTTP on loopback is observed. This is not evidence of public-network interception. Verify binding and account for local threat scope. |

## Connection to existing register

T-01 remains confirmed solely by the manual Bob/basket-6 evidence. T-02 through T-06 remain untested hypotheses. The engine did not execute the planned tests or validate ownership mitigations. Keep manual threat IDs and generated rule IDs separate; add related rule references to the existing register only after triage.

## Warnings and limitations

- The engine emitted two warnings that the script rule `accidental-secret-leak` shadows a built-in rule. The exact warnings are retained in `threagile-run.log`; they are tool warnings, not findings in Juice Shop.
- The report depends on conservative, sometimes unverified model inputs listed in `model-notes.md`.
- Generated RAA percentages are model-derived metrics, not measured security coverage or a pass grade.
- Threat Dragon passed schema and identifier checks; import/layout confirmation in the desktop application remains a user step.
- Full pipeline/registry/identity reconciliation and the remaining lab requirements still need review. These artifacts alone do not establish assignment completion.

## Reproducing this run

Build the pinned upstream revision with Go 1.26.0 and Graphviz installed. From the upstream source directory, the build command used was:

```sh
go build -mod=mod -buildvcs=false -o ../threagile ./cmd/threagile
```

From a directory containing this package and the built binary:

```sh
./threagile analyze-model --model threagile-unit05.yaml --output analysis --skip-report-pdf --skip-report-adoc --skip-risks-excel --skip-tags-excel
```

This produces JSON results and PNG diagrams. No PDF report is claimed. See `analysis/risks.json`, `analysis/stats.json`, and both diagrams.

Upstream: https://github.com/Threagile/threagile/tree/74e323ed635f026ca85bd61b5082f0da053ba1b2
