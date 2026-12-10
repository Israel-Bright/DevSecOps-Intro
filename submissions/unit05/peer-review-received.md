# Lab 5 — Peer Review Received

- Reviewer: thompmic
- Date: December 10, 2026
- Review outcome: Approved
- Source: https://github.com/Israel-Bright/DevSecOps-Intro/pull/2

## Reviewer feedback — verbatim

> The architecture diagram clearly shows the browser, application, database, and Docker boundary. The basket screenshots also demonstrate the difference between authentication and authorization: a missing token returns 401, but Bob can still retrieve another user’s basket.
> One improvement would be to label the data flows with their corresponding threat IDs so readers can connect the diagram to the threat register. I also suggest adding a planned test for whether Bob can modify another user’s basket, since the current evidence only confirms unauthorized reading.
> The documentation clearly distinguishes confirmed findings from untested threats and proposed mitigations.

## Review dispositions

| Suggestion | Decision | Action taken | Status |
|---|---|---|---|
| Connect diagram flows to threat IDs | Accepted | Added a diagram-to-threat mapping table in architecture-v2.md. This connects existing flows and components to T-01 through T-06 without changing the PNG. | Documentation completed |
| Add a cross-user basket modification test plan | Accepted | Expanded threat-register.md with preparation, positive and negative tests, expected results, before-and-after state checks, and evidence requirements. | Test plan completed; test not performed |

## Updated documents

- [Architecture and threat mapping](architecture-v2.md#diagram-to-threat-mapping)
- [Threat register and expanded test plan](threat-register.md)

The review approval does not mean the proposed security mitigations
have been implemented or validated.
