# Bill Payments — Admin API Contract

**Audience:** Frontend (web admin dashboard)
**Status:** DRAFT for sign-off (task C3). Backend is being built against this now. Build your screens against the sample responses below, then point at staging when each section is marked live.
**Owner:** Yerins (admin part). The customer part (mobile) is a separate contract owned by Fatai. The **status list in §2 is shared** by both, so the admin always sees the same status the customer sees.
**Changes after sign-off:** agreed by Yerins, Fatai, Sarah and the designer.

---

## 1. Basics

| | |
|---|---|
| Base URL (staging) | `https://api-staging.riverly.ng` |
| Base URL (prod) | `https://api.riverly.ng` |
| Prefix | `/api/v1/admin/bills` |
| Auth | `Authorization: Bearer <admin JWT>` only. The legacy `X-Admin-Key` is **not** accepted on these endpoints. |
| Roles | Read the admin's role from the JWT `role` claim (same token you already use). Hide a button when the role is not in that endpoint's **Roles** list (W13). The server enforces it anyway. |
| Money | Naira as decimal numbers (`2500.00`). Currency is always `NGN` in v1. |
| Dates | ISO-8601 UTC (`2026-10-12T09:14:03Z`). Date-only filters (`from`, `to`) are **WAT calendar days**, `yyyy-MM-dd`, inclusive. |
| Masking | Customer phone, email, name, account number and the customer's bill number (meter / smartcard / account ID) come back masked, e.g. `0803•••••17`, `A••••••`, `45••••••789`. Same as the other admin screens. |

### Response envelope (every endpoint except CSV)

```json
{ "status": true, "message": "…", "data": { … } }
```

### Errors

| HTTP | When | Body |
|---|---|---|
| 400 | Bad filter / invalid action for the payment's state | `{ "status": false, "message": "Only processing or failed payments can be refunded." }` |
| 401 | Missing / expired token → send to login | `{ "status": false, "message": "Unauthorized" }` |
| 403 | Logged in but the role can't do this → show a permission message, **don't** log out | `{ "status": false, "message": "This action requires one of these admin roles: FinancialControl, SuperAdmin." }` |
| 404 | Unknown id | `{ "status": false, "message": "Bill payment not found." }` |
| 409 | Conflict: someone else already acted (refund request already open, already approved, etc.) → refresh the record | `{ "status": false, "message": "A refund request is already open for this payment." }` |
| 429 | Rate limit on re-check / resend | `{ "status": false, "message": "Please wait 30 seconds before re-checking this payment again." }` |
| 503 | Re-check / refund approval while the payment team's refund & re-check functions aren't deployed yet. Nothing changed; the refund request stays Pending. Show the message. | `{ "status": false, "message": "This action isn't available yet: …" }` |

### Paged list shape

```json
{ "items": [ … ], "page": 1, "pageSize": 50, "totalCount": 1234, "totalPages": 25 }
```
`page` starts at 1. `pageSize` defaults to 50, max 200.

---

## 2. Payment statuses (shared with the customer app)

Exactly four, the same words the customer sees:

| `status` | Meaning | Customer sees |
|---|---|---|
| `Processing` | Money has left the customer's balance; we're waiting on the provider. Re-checked automatically until it settles. | "Processing" |
| `Successful` | Bill paid. Receipt (and token for electricity) available. | "Successful" |
| `Refunded` | Bill not delivered; money went back to the customer (automatically, or by a manual refund). | "Refunded" |
| `Failed` | Stopped **before** any money was taken (e.g. low balance, invalid number). Nothing to refund. | "Failed" |

Two extra fields on every payment help ops find trouble:

- `stage`: the internal step, for the detail page only. Values: `Created`, `Debited`, `SentToProvider`, `ProviderProcessing`, `Paid`, `ProviderFailed`, `Refunding`, `Refunded`, `RefundFailed`, `NotCharged`.
- `needsAttention` (bool) + `attentionReason`: `true` when a human should look. Reasons:
  - `StuckProcessing`: Processing for more than 30 minutes.
  - `RefundFailed`: the provider failed and the automatic refund also failed. **The customer is out of pocket.**
  - `ReconMismatch`: the daily reconciliation disagrees with the provider.
  - `RefundRequestOpen`: a manual refund is waiting for approval.

**Categories:** `Airtime`, `Data`, `Internet`, `CableTv`, `Electricity`.
**Product (the "app" filter):** `Personal` in v1. `Sme` and `Corporate` come later, same endpoints.

---

## 3. Roles (proposed, to be confirmed by Femi)

| Role | Can |
|---|---|
| `SuperAdmin` | Everything, but **can never approve their own refund request** |
| `Operations` | View, re-check, resend, **request** manual refund, switch billers on/off, re-run reconciliation |
| `FinancialControl` | View, re-check, resend, **approve/reject** manual refund, re-run reconciliation |
| `Compliance`, `Admin` | View only |
| Others | No access to bill payments (403) |

"View roles" below = `SuperAdmin, Operations, FinancialControl, Compliance, Admin`.

---

## 4. Payments

### 4.1 `GET /payments`: list (W1)
**Roles:** view roles

Query (all optional):

| Param | Example | Notes |
|---|---|---|
| `status` | `Processing` | comma-separated allowed: `Processing,Refunded` |
| `category` | `Electricity` | |
| `billerId` | `6c1f…` | catalogue biller id (from §6) |
| `product` | `Personal` | |
| `from`, `to` | `2026-10-01` | WAT days, inclusive; max range 92 days |
| `needsAttention` | `true` | |
| `reference` | `RVB-20261012-8F3K2Q` | exact match on our or the provider's reference |
| `userId` | `…` | same as §4.3 |
| `sort` | `attention` (default) \| `newest` \| `amount` | `attention` = needsAttention first, then Processing, then newest |
| `page`, `pageSize` | `1`, `50` | |

Response `data` (paged):
```json
{
  "items": [
    {
      "id": "0b9a2c1e-6a51-4c8f-9a0e-3f3c1d2b7e11",
      "reference": "RVB-20261012-8F3K2Q",
      "providerReference": "FLW-BPUSSD-17286543",
      "product": "Personal",
      "category": "Electricity",
      "billerId": "6c1f9a52-1d7e-4b0b-8c1a-9a1b2c3d4e5f",
      "billerName": "Ikeja Electric Prepaid",
      "packageName": null,
      "customerNumber": "45••••••789",
      "customerName": "A••••••",
      "amount": 5000.00,
      "fee": 100.00,
      "total": 5100.00,
      "status": "Successful",
      "stage": "Paid",
      "needsAttention": false,
      "attentionReason": null,
      "user": { "id": "3e2d…", "name": "Y••••••", "phone": "0901•••••16" },
      "createdAt": "2026-10-12T09:14:03Z",
      "completedAt": "2026-10-12T09:14:09Z"
    }
  ],
  "page": 1, "pageSize": 50, "totalCount": 1, "totalPages": 1
}
```

### 4.2 `GET /payments/{id}`: detail with timeline (W2)
**Roles:** view roles

Response `data`: everything in a list item, plus:
```json
{
  "id": "0b9a2c1e-…",
  "...": "all list-item fields",
  "commission": 37.50,
  "coreBankingDebitReference": "CBS-DR-99213",
  "refundReference": null,
  "failureReason": null,
  "token": "1234-5678-9012-3456-7890",
  "units": "52.3 kWh",
  "tokenMasked": false,
  "timeline": [
    { "at": "2026-10-12T09:14:03Z", "type": "Created",        "detail": "Payment started from Riverly Personal", "actor": null },
    { "at": "2026-10-12T09:14:04Z", "type": "Debited",        "detail": "₦5,100.00 taken from balance",          "actor": null },
    { "at": "2026-10-12T09:14:05Z", "type": "SentToProvider", "detail": "Sent to Flutterwave",                   "actor": null },
    { "at": "2026-10-12T09:14:09Z", "type": "Paid",           "detail": "Token issued",                          "actor": null },
    { "at": "2026-10-12T09:14:10Z", "type": "NotificationSent","detail": "Push ✓ · SMS ✓ · Email ✓",            "actor": null },
    { "at": "2026-10-12T10:02:41Z", "type": "Resent",         "detail": "Token resent by SMS and push",          "actor": { "id": "…", "email": "j••••e@riverly.ng", "role": "Operations" } }
  ],
  "refundRequests": [],
  "actions": { "canRecheck": true, "canResend": true, "canRequestRefund": false }
}
```
- `token` is shown in full to `SuperAdmin` and `Operations` (support reads it back to customers). Other roles get it masked with `tokenMasked: true`. `token`/`units` are `null` for non-electricity.
- `actions` already accounts for **both** the payment's state **and** the caller's role, so just show or hide buttons from it.

### 4.3 `GET /customers/{userId}/payments`: customer profile tab (W3)
**Roles:** view roles. Same query params and response as §4.1 (`userId` fixed).

### 4.4 `GET /summary`: summary cards (W8)
**Roles:** view roles
Query: `from`, `to` (WAT days, default last 7 days), `product`, `category`.
```json
{
  "from": "2026-10-06", "to": "2026-10-12",
  "totalCount": 1840, "totalValue": 9235400.00,
  "successfulCount": 1791, "processingCount": 6, "refundedCount": 31, "failedCount": 12,
  "successRate": 0.9776,
  "fees": 64200.00, "commission": 92770.00,
  "needsAttentionCount": 3,
  "byBiller": [
    { "billerId": "…", "billerName": "MTN Airtime", "category": "Airtime",
      "count": 802, "value": 1803000.00, "successRate": 0.995 }
  ],
  "byDay": [ { "date": "2026-10-06", "count": 251, "value": 1290300.00, "successRate": 0.98 } ]
}
```
`successRate` = successful ÷ (successful + refunded). `Failed` (never charged) and `Processing` are left out. Show as a percentage.

### 4.5 `GET /stuck`: stuck payments queue (W4)
**Roles:** view roles
Query: `olderThanMinutes` (default 30), `page`, `pageSize`. Same item shape as §4.1, oldest first, plus `"processingForMinutes": 47`.

### 4.6 `GET /refunds/automatic`: automatic refunds list (W5)
**Roles:** view roles
Query: `from`, `to`, `billerId`, `page`, `pageSize`. Item shape as §4.1 plus `"refundedAt"`, `"refundReason": "Provider reported failure"`. Read-only.

### 4.7 `GET /payments/export`: CSV (W1 export button)
**Roles:** view roles. Same filters as §4.1.
- Returns `text/csv` as a file download (`bill-payments-2026-10-01_2026-10-12.csv`). Not wrapped in the envelope.
- Headers: `X-Total-Count` = matching rows; `X-Truncated: true` if over 5,000 rows (only the first 5,000 are in the file, so show "narrow your filter").
- Masked the same way as the API. Every export is recorded in the activity log.

---

## 5. Actions (W6, W7)

All actions return the **updated payment** (the §4.2 shape) so you can re-render without a second call, except where noted.

### 5.1 `POST /payments/{id}/recheck`
**Roles:** `SuperAdmin, Operations, FinancialControl`. No body.
Asks the provider for the latest status right now. `200` with the updated payment (status may be unchanged). `429` if re-checked in the last 30 s.

### 5.2 `POST /payments/{id}/resend`
**Roles:** `SuperAdmin, Operations, FinancialControl`
```json
{ "channels": ["Push", "Sms"] }
```
Optional; default `["Push","Sms"]`. `Email` also allowed. Only for `Successful` payments (receipt; token for electricity) and `Refunded` (refund notice). `200` with `data: { "queued": true }`. Delivery shows up in the timeline within a minute. Max 3 resends per payment per day (`429`).

### 5.3 Manual refund (two people)

For the rare case the system can't settle on its own. **One admin requests, a different admin approves.** The approver can never be the requester, not even a SuperAdmin.

On approval the backend **checks the provider live first**. If the provider now says the bill was paid, the refund is refused and the payment flips to `Successful`. The approve call then returns `409` with `"The provider confirmed this bill was paid; no refund made."`

**Request:** `POST /payments/{id}/refund-requests`. **Roles:** `SuperAdmin, Operations`
```json
{ "reason": "Customer says token never arrived; provider shows failed since 09:20." }
```
`reason` is required, 10–500 chars. Allowed only when `status` is `Processing` (for more than 30 min) or `stage` is `RefundFailed`. `201`:
```json
{
  "id": "a41d…", "billPaymentId": "0b9a…", "amount": 5100.00,
  "status": "Pending", "reason": "…",
  "requestedBy": { "id": "…", "email": "j••••e@riverly.ng", "role": "Operations" },
  "requestedAt": "2026-10-12T10:05:00Z",
  "decidedBy": null, "decidedAt": null, "decisionNote": null
}
```
`409` if a request is already open for this payment.

**List:** `GET /refund-requests?status=Pending&page=1&pageSize=50`. **Roles:** view roles. Paged list of the shape above, plus `"payment"`: a §4.1 list item.

**Approve:** `POST /refund-requests/{id}/approve`. **Roles:** `SuperAdmin, FinancialControl`
```json
{ "note": "Confirmed on Flutterwave dashboard." }
```
`note` is optional. Returns `200` with the request (`status: "Approved"`) and `data.payment` updated (`status: "Refunded"`). Errors:
- `403` `"You can't approve a refund you requested."`
- `409` if it was already decided, another admin is approving it at the same moment, or the provider says paid (see above). In the provider-says-paid case `data` still carries the request (`status: "Rejected"`) and the updated payment.
- `503` until the payment team's refund function is deployed (the request stays `Pending`).

**Reject:** `POST /refund-requests/{id}/reject`. **Roles:** `SuperAdmin, FinancialControl`
```json
{ "note": "Provider confirmed delivered; customer to check meter." }
```
`note` is required. `200` with `status: "Rejected"`.

Refund request statuses: `Pending`, `Approved`, `Rejected`, `Failed` (approved but the money move failed; the payment stays `needsAttention`).

---

## 6. Biller catalogue switches (W11)

Turning something off hides it from the app **immediately** (no app release) and blocks new payments to it. Categories, billers and packages are synced from the provider daily. Your on/off choice is never overwritten by the sync.

### 6.1 `GET /catalogue`
**Roles:** view roles. Query: `category` (optional), `includeUnavailable` (default `true`).
```json
{
  "lastSyncedAt": "2026-10-12T02:00:41Z",
  "categories": [
    {
      "id": "c7e1…", "code": "Electricity", "name": "Electricity",
      "isEnabled": true, "isAvailableAtProvider": true, "isVisibleToCustomers": true,
      "updatedBy": { "email": "j••••e@riverly.ng", "role": "Operations" }, "updatedAt": "2026-10-10T14:00:00Z",
      "billers": [
        {
          "id": "6c1f…", "name": "Ikeja Electric Prepaid", "logoUrl": "https://…",
          "isEnabled": true, "isAvailableAtProvider": true, "isVisibleToCustomers": true,
          "minAmount": 1000.00, "maxAmount": 500000.00, "packageCount": 1,
          "updatedBy": null, "updatedAt": null
        }
      ]
    }
  ]
}
```
`isVisibleToCustomers` = enabled **and** available at the provider, at every level above it. If `isAvailableAtProvider` is false, the provider dropped it; show it greyed out with "unavailable at provider".

### 6.2 `PATCH /catalogue/categories/{id}` and `PATCH /catalogue/billers/{id}`
**Roles:** `SuperAdmin, Operations`
```json
{ "isEnabled": false, "reason": "IE prepaid failing at provider since 08:00" }
```
`reason` is required. `200` returns the updated category/biller.

### 6.3 `POST /catalogue/sync`
**Roles:** `SuperAdmin, Operations`. Triggers a sync now. `202` with `data: { "started": true }`. `409` if a sync is already running.

---

## 7. Provider balance (W9)

### `GET /provider/balance`
**Roles:** view roles
```json
{
  "provider": "Flutterwave", "currency": "NGN",
  "balance": 2350000.00, "capturedAt": "2026-10-12T09:10:00Z",
  "warningThreshold": 500000.00, "criticalThreshold": 100000.00,
  "level": "Ok",
  "history": [ { "at": "2026-10-11T09:10:00Z", "balance": 3120000.00 } ]
}
```
- `level`: `Ok | Low | Critical | Unknown`. `Unknown` means we couldn't reach the provider for the last 3 checks, so show it as a warning.
- `history`: last 7 days, one point per hour.
- Finance gets an email alert on its own; this screen is for watching.

---

## 8. Reconciliation (W10)

Each day's payments are matched against the provider's records (runs daily for the previous WAT day).

### 8.1 `GET /reconciliation/runs?from&to&page&pageSize`
**Roles:** view roles
```json
{
  "items": [
    {
      "date": "2026-10-11", "status": "Completed",
      "ourCount": 263, "ourValue": 1310200.00,
      "providerCount": 262, "providerValue": 1305200.00,
      "matchedCount": 261, "mismatchCount": 2, "openMismatchCount": 1,
      "startedAt": "2026-10-12T01:00:03Z", "finishedAt": "2026-10-12T01:00:19Z", "error": null
    }
  ],
  "page": 1, "pageSize": 50, "totalCount": 1, "totalPages": 1
}
```
Run `status`: `Running | Completed | Failed`.

### 8.2 `GET /reconciliation/runs/{date}`
**Roles:** view roles. The run (above) plus `items`, the mismatches:
```json
{
  "id": "e5a0…", "mismatchType": "ChargedNotDelivered", "severity": "Critical",
  "billPaymentId": "0b9a…", "ourReference": "RVB-…", "providerReference": "FLW-…",
  "ourStatus": "Successful", "providerStatus": "failed",
  "ourAmount": 5000.00, "providerAmount": 5000.00,
  "resolvedAt": null, "resolvedBy": null, "resolutionNote": null
}
```

| `mismatchType` | Meaning | Severity |
|---|---|---|
| `ChargedNotDelivered` | We say Successful/Processing; provider says failed or has no record. Customer may have paid for nothing. | Critical |
| `DeliveredButRefunded` | Provider delivered, but we refunded. Riverly lost the money. | High |
| `DeliveredNotCharged` | Provider delivered, but we never charged the customer. Riverly lost the money. | High |
| `ProviderOnly` | Provider has a payment we have no record of. | High |
| `AmountMismatch` | Amounts differ. | Medium |
| `StillProcessing` | Ours was still Processing at the cut-off. Usually clears itself. | Low |

### 8.3 `POST /reconciliation/items/{id}/resolve`
**Roles:** `SuperAdmin, Operations, FinancialControl`
```json
{ "note": "Manual refund approved, request a41d…" }
```
`note` is required. Marking resolved doesn't move money; use the payment's actions for that.

### 8.4 `POST /reconciliation/run?date=2026-10-11`
**Roles:** `SuperAdmin, Operations, FinancialControl`. Re-runs a day (replaces that day's report; resolutions on still-present mismatches are kept). `202`. `409` if a run for that day is in progress.

### 8.5 `GET /reconciliation/runs/{date}/export`
CSV of the mismatches; same CSV rules as §4.7.

---

## 9. Activity log (W12)

Every admin action on bill payments is recorded: switch toggles, sync triggers, re-checks, resends, refund requests/approvals/rejections, reconciliation re-runs and resolutions, and CSV exports.

### `GET /activity`
**Roles:** view roles
Query: `actorId`, `action`, `targetId` (a payment, biller or refund-request id), `from`, `to`, `page`, `pageSize`.
```json
{
  "items": [
    {
      "id": "…", "at": "2026-10-12T10:05:00Z",
      "actor": { "id": "…", "email": "j••••e@riverly.ng", "role": "Operations" },
      "action": "RefundRequested",
      "targetType": "BillPayment", "targetId": "0b9a…",
      "summary": "Requested refund of ₦5,100.00",
      "reason": "Customer says token never arrived…",
      "before": { "status": "Processing" }, "after": { "refundRequest": "Pending" }
    }
  ],
  "page": 1, "pageSize": 50, "totalCount": 1, "totalPages": 1
}
```
`action` values: `BillerSwitched`, `CategorySwitched`, `CatalogueSyncTriggered`, `PaymentRechecked`, `NotificationResent`, `RefundRequested`, `RefundApproved`, `RefundRejected`, `ReconciliationRerun`, `ReconciliationItemResolved`, `PaymentsExported`, `ReconciliationExported`.

---

## 10. Build status

Built and tested on a local copy of the API (2026-10-11). Not on staging yet.

| Section | State |
|---|---|
| §4 Payments (read), CSV | built |
| §5 Re-check, refund approve | built; returns `503` until the payment team's re-check/refund functions are deployed |
| §5 Resend, refund request/reject/list | built |
| §6 Catalogue + switches | built; empty until Flutterwave keys are added and the first sync runs |
| §7 Provider balance | built; `level: "Unknown"` until Flutterwave keys are added |
| §8 Reconciliation | built; runs once Flutterwave keys are added |
| §9 Activity log | built |

This table gets updated as each part goes live on staging.
