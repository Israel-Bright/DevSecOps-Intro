# Lab 5 — Peer Review Received

- Reviewer: thompmic
- Date: December 10, 2026
- Review outcome: Approved
- Source: https://github.com/Israel-Bright/DevSecOps-Intro/pull/2

## Reviewer feedback — verbatim

> The architecture diagram clearly shows the browser, application, database, and Docker boundary. The basket screenshots also demonstrate the difference between authentication and authorization: a missing token returns 401, but Bob can still retrieve another user’s basket.
> One improvement would be to label the data flows with their corresponding threat IDs so readers can connect the diagram to the threat register. I also suggest adding a planned test for whether Bob can modify another user’s basket, since the current evidence only confirms unauthorized reading.
> The documentation clearly distinguishes confirmed findings from untested threats and proposed mitigations.

## Response plan

| Suggestion | Disposition | Planned action | Status |
|---|---|---|---|
| Connect diagram flows to threat IDs | Accept | Add threat-ID labels or a mapping beside the diagram so readers can locate related threat-register entries. | Pending |
| Add a cross-user basket modification test plan | Accept | Expand the existing T-03/I-4 validation plan with explicit steps, expected rejection, and a check that the other user's basket remains unchanged. | Pending; test not performed |

The review approval does not mean the proposed security mitigations
have been implemented or validated.
