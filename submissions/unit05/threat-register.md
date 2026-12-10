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
