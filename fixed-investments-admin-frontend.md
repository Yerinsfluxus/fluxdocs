# Fixed Offer Investments — Admin Dashboard

**Audience:** Frontend (web)
**Status:** Backend live on production; FE can start building immediately.

This is the spec for the **admin** side of the Fixed Offer Investment product. The customer-facing side (mobile) is separate and already wired up across Personal / SME / Corporate apps.

You're building an internal web app the operations team uses to create investment offers, monitor live investments, and audit changes. Think of it as an internal banking console, not a customer product.

---

## Base URL

| Environment | URL |
|---|---|
| Staging | `https://api-staging.riverly.ng` |
| Production | `https://api.riverly.ng` |

---

## Authentication

Two auth paths are live in the backend during the transition window:

- **JWT (preferred)** — per-user admin login backed by `adminUsers` + invitations. **Live on staging now** (`api-staging.riverly.ng`). Rolling to production after a short bake.
- **`X-Admin-Key` (legacy)** — the shared-secret header. Still accepted on all existing admin controllers so we don't break the dashboard during rollout. Will be removed once every ops user is migrated to JWT.

**Getting onboarded:** Yerins sends you an admin invitation by email (Resend → `Sarahwithemail@gmail.com`). You'll land on `/accept-invite?token=…`, set a password, and you're logged in. From there everything in this doc is reachable. Until that invitation lands, you can also point at staging with the legacy `X-Admin-Key` (ask Yerins out-of-band) to start wiring up screens.

Either header works on every existing admin endpoint listed below. The new `/admin/auth/*` and `/admin/users/*` endpoints are JWT-only.

**Role gating on offer mutations (added 14 Jul 2026):** the write endpoints — create offer, edit offer, activate/deactivate, retry-payout, and the staging-only process-maturities trigger — require a **SuperAdmin JWT**. The legacy `X-Admin-Key` **no longer works for writes** (it still works for reads during the migration window). An `Admin`-role JWT can read everything (offers, investments, reports, audit) but gets `403` with `"Only a super admin can create or change fixed offers…"` on writes — show a permission message, don't treat it as logged-out (that's `401`).

### JWT — `POST /api/v1/admin/auth/login`

```
POST /api/v1/admin/auth/login
Content-Type: application/json

{ "email": "jane@riverly.ng", "password": "…" }
```

Successful response:
```json
{
  "status": true,
  "message": "Login successful.",
  "data": {
    "token": "<jwt>",
    "expiresAt": "2026-07-01T03:00:00Z",
    "user": {
      "id": "…", "email": "jane@riverly.ng", "fullName": "Jane Doe",
      "role": "SuperAdmin",  "status": "Active",
      "lastLoginAt": "…", "createdAt": "…", "createdBy": "Ops Lead"
    }
  }
}
```

The FE then sends `Authorization: Bearer <jwt>` on every subsequent request. JWT expiry is 8 hours.

Login behaviour to know about:
- Wrong email, wrong password, Suspended, and Pending all return the same `"Invalid email or password."` message — deliberate, prevents email enumeration.
- 5 failed attempts → account locked for 15 minutes. Locked accounts return `"Your account is locked, please contact a super-admin."` explicitly so legit users know to escalate.
- Status changes (suspend / re-activate / password reset) bump a `TokenVersion` server-side, so already-issued JWTs stop working on the very next request — no waiting for expiry.

### Invitation flow

How a new admin gets onboarded — the FE owns the `/accept-invite` page:

1. SuperAdmin calls `POST /api/v1/admin/auth/invitations` with `{ email, fullName, role }`. Server emails the invitee a link of the form `${Admin:AdminPanelUrl}/accept-invite?token=…`. **The token only ever appears in the email and the URL — never log it.**
2. Invitee lands on `/accept-invite?token=…`. FE calls `GET /api/v1/admin/auth/invitations/{token}` (anonymous) to validate it. Response:
   ```json
   { "data": { "valid": true, "email": "…", "fullName": "…", "role": "Admin", "expiresAt": "…", "reason": null } }
   ```
   Render a "set your password" form when `valid: true`. When `valid: false`, render the `reason` string ("expired", "already accepted", "invalid").
3. FE calls `POST /api/v1/admin/auth/invitations/{token}/accept` with `{ password, confirmPassword }`. Server returns the same `AdminAuthResponse` shape as login — the user is signed in immediately.

Password policy: ≥12 chars, at least one uppercase, one lowercase, one digit, one symbol.

### Manage-admins surface (SuperAdmin only)

| Endpoint | Purpose |
|---|---|
| `GET    /api/v1/admin/users` | List all admin users. |
| `PATCH  /api/v1/admin/users/{id}/status` | `{ "status": "Suspended" \| "Active" }`. Self-suspend forbidden; last-SuperAdmin-standing forbidden. |
| `POST   /api/v1/admin/users/{id}/reset-password` | Flips target back to `Pending`, emails a fresh accept-invite. Use this for "they forgot their password" — no self-serve in v1. |
| `GET    /api/v1/admin/auth/invitations` | List outstanding (unaccepted, unexpired) invitations. |
| `DELETE /api/v1/admin/auth/invitations/{id}` | Revoke an invitation before it's accepted. |
| `POST   /api/v1/admin/auth/invitations` | `{ email, fullName, role }`. Re-posting for the same email refreshes the existing invitation in place. |

**Roles (added 19 Aug 2026 — Femi's "Admin Roles" ticket):** `role` accepts `"SuperAdmin" | "Admin" | "Compliance" | "CreditRisk" | "Sales" | "FinancialControl" | "BusinessManager" | "Operations"`. The invite form's role dropdown should list all eight. The first six existing endpoints (users list, status, reset-password, invitations) are unaffected — the new roles just add more valid values, everything else works the same. The three new roles that matter for the fixed-investment approval queue are **Operations** (creates offers), **Compliance** (first-level approval), and **BusinessManager** (final approval alongside plain `Admin`) — see the maker-checker flow below.

`AdminUserResponse` shape:
```ts
{
  id: string,
  email: string,
  fullName: string,
  role: "SuperAdmin" | "Admin" | "Compliance" | "CreditRisk" | "Sales" | "FinancialControl" | "BusinessManager" | "Operations",
  status: "Active" | "Suspended" | "Pending" | "Locked",
  lastLoginAt: string | null,
  createdAt: string,
  createdBy: string | null   // fullName of inviting SuperAdmin
}
```

`AdminPendingInvitationResponse` shape:
```ts
{
  id: string, email: string, fullName: string,
  role: "SuperAdmin" | "Admin" | "Compliance" | "CreditRisk" | "Sales" | "FinancialControl" | "BusinessManager" | "Operations",
  expiresAt: string, createdAt: string,
  invitedBy: string | null
}
```

### Bootstrap (one-time per environment)

`POST /api/v1/admin/auth/bootstrap` creates the very first SuperAdmin. Gated by the legacy `X-Admin-Key` header AND a server-side `Admin:BootstrapEnabled=true` flag (plus dev mode). Returns 403 once any admin user exists. FE doesn't need a screen for this — Yerins runs it once with curl per environment.

### Legacy header — still works during transition

```
GET /api/v1/admin/fixed-investments/offers
X-Admin-Key: <the shared key>
X-Admin-Actor: jane@riverly.ng    (optional — populated into the audit log)
```

Both auth headers feed the same controller. When a JWT is present, the audit-log actor comes from the JWT subject (`admin:{id}:{email}`); when the legacy key is used, the actor falls back to the `X-Admin-Actor` / `X-Admin-Reviewer` header.

### How the FE should structure auth

1. **Single `getAuthHeader()` interceptor.** Today it can return either `{ 'X-Admin-Key': key }` or `{ 'Authorization': 'Bearer ' + jwt }` depending on a feature flag. Once every ops user is migrated, drop the legacy branch.
2. **Build the email/password login screen against `/admin/auth/login` from day one** — it's already live on the backend. Keep the legacy "paste shared key" path behind a feature flag as a fallback.
3. **Store the JWT in memory only.** Persist only `expiresAt` (so you know when to prompt for re-login) — never the token itself.
4. **Treat 401 as "session ended"** and redirect to login. With `TokenVersion`, this happens immediately after suspend / reset / lockout, not just on natural expiry.
5. **`/accept-invite?token=…`** is a public route; don't gate it behind login.
6. **Manage-admins page** lives behind a SuperAdmin role check (read `role` from the login response and hide the route entirely for `Admin`).
7. **Drop the `X-Admin-Actor` header on requests that already carry a JWT.** The backend reads the actor from the JWT subject in that case; sending the header still works but it's redundant.

---

## Envelope shape (all admin endpoints)

Every successful response is wrapped in our standard envelope:

```json
{
  "status": true,
  "message": "Fixed offer created.",
  "data": { ... }
}
```

On failure:

```json
{
  "status": false,
  "message": "Issue size cannot be less than maximum amount.",
  "data": null
}
```

Validation errors (HTTP 400 from ASP.NET) come in a slightly different shape:

```json
{
  "status": false,
  "message": "Please check the highlighted fields and try again.",
  "data": null,
  "errors": { "interestRatePercent": "must be between 0.0001 and 100" }
}
```

The FE should read `status` first, then either render `data` or render `message` + the per-field `errors` map.

---

## Concepts

- **Offer** — a fixed-rate investment product. Admin sets the rate, maturity date, min/max per investor, total issue size, and active/inactive status. Customers see only active offers with capacity remaining.
- **Investment** — a customer's individual investment in an offer. Created by the customer app (Personal / SME / Corporate); the admin dashboard is read-only on this side.
- **Audit log** — every offer create/update/status-change is captured with a JSON before/after snapshot.

Offer status:
- `Inactive` (0) — admin can edit; not visible to customers.
- `Active` (1) — visible to customers (assuming capacity remains **and** the offer hasn't entered its subscription close window — see below).
- `PendingComplianceApproval` (2) — **new, 19 Aug 2026.** Just created, invisible to customers; awaiting the Compliance role's first-level approval.
- `PendingFinalApproval` (3) — passed Compliance; awaiting BusinessManager or Admin's final approval. Still invisible to customers.
- `Rejected` (4) — declined at either stage. Terminal — a rejected offer can never re-enter the pipeline or become Active; a corrected version has to be created fresh.

**Maker-checker on offer creation (added 19 Aug 2026, Femi's requirement):** `POST offers` no longer creates a live offer — every new offer starts `PendingComplianceApproval` regardless of the `status` field you send, and only becomes `Active` after both approval stages pass (see the two new endpoints below). This is a real workflow change: **build an "Offers awaiting approval" queue view** (filter the list by the two Pending statuses) with Approve/Reject actions, and badge non-Active/Inactive statuses clearly in the main list so ops isn't confused about why a "created" offer isn't showing to customers. Show `lastReviewNote` (the latest approval comment or rejection reason) on the offer detail/queue row.

**Withholding tax (added 15 Aug 2026):** every offer has `withholdingTaxRatePercent` (default **10**, range 0–100, editable per offer) — WHT charged on the **interest** at payout, per Nigerian practice. Show it in the offer form as "Withholding tax ___ % on interest". It's snapshotted onto each investment at purchase, deducted from the maturity payout (customer receives principal + interest − WHT), and disclosed in the customer's Investment Offer Letter PDF (auto-emailed on placement). Investment rows in admin views include `withholdingTaxAmount` and `netMaturityValue`.

**Subscription close window (added 14 Jul 2026):** every offer has `subscriptionCloseDays` (default **7**, range 0–365, editable per offer). Once fewer than that many days remain to maturity, the offer disappears from customer lists and the API refuses new investments with `"This offer is no longer accepting new investments."` — even though status is still `Active` and capacity may remain. Existing investments are unaffected. `0` means the offer stays open until maturity day. In the admin offer form, show this as "Close to new investments ___ days before maturity". The admin list/detail should badge offers currently inside their window (`tenorDays <= subscriptionCloseDays`) as **"Closed to new investments"** so ops isn't confused about why customers can't see an active offer.

Investment status:
- `Active` (0) — money sitting in the offer, accruing.
- `Matured` (1) — principal + interest paid back to the customer's account. Done.
- `Failed` (3) — **live as of 14 Jul 2026.** The maturity payout failed 8 consecutive job passes (~2 hours) and stopped auto-retrying. The customer has NOT been paid. These need ops attention: show them prominently (red badge, top of list), render `lastPayoutError` / `payoutAttempts` / `lastPayoutAttemptAt` from the admin response, and offer a "Retry payout" action (endpoint below).
- `Cancelled` (2) — still reserved / unused.

Customers can invest from **Personal**, **SME**, or **Corporate** products. Each investment row carries a `productType` field. For admin views, treat these as distinct rows even when the customer is the same human.

---

## Endpoints

All paths below are prefixed `https://api.riverly.ng` (or `api-staging.riverly.ng`).

### Offers — admin CRUD

#### List offers

```
GET /api/v1/admin/fixed-investments/offers
GET /api/v1/admin/fixed-investments/offers?status=Active
GET /api/v1/admin/fixed-investments/offers?status=Inactive
```

Returns `data: FixedInvestmentOfferSummary[]`, ordered newest first.

#### Get one offer

```
GET /api/v1/admin/fixed-investments/offers/{offerId}
```

Returns `data: FixedInvestmentOfferDetail`. Includes inactive offers (the admin endpoint differs from the customer endpoint in this respect).

#### Create offer

```
POST /api/v1/admin/fixed-investments/offers
Content-Type: application/json
Authorization: Bearer <JWT with role Operations or SuperAdmin>

{
  "productName": "Riverly Q3 Fixed Income",
  "interestRatePercent": 12.5,
  "maturityDate": "2026-12-15",
  "minimumAmount": 1000,
  "maximumAmount": 5000000,
  "issueSize": 100000000,
  "status": "Active",
  "interestCalculationMethod": "SimpleInterestActual365"
}
```

Requires the **Operations** role (or SuperAdmin). `status` in the request body is ignored — the created offer always starts `PendingComplianceApproval`. `403` with a clear message for any other role.

Server validations:
- Product name 2–150 chars
- Interest rate strictly between 0 and 100
- Maturity date must be in the future (Africa/Lagos)
- Min ≤ Max ≤ Issue size
- Issue size > 0

Returns `201` with the created offer, status `PendingComplianceApproval`.

#### Approve offer (maker-checker, added 19 Aug 2026)

```
POST /api/v1/admin/fixed-investments/offers/{offerId}/approve
{ "comment": "Terms look right." }   // optional
```

Open to any authenticated admin — the backend checks the role that's actually required for whichever stage the offer is currently in:
- Offer is `PendingComplianceApproval` → caller must hold **Compliance** (or SuperAdmin). Success moves it to `PendingFinalApproval`.
- Offer is `PendingFinalApproval` → caller must hold **BusinessManager** or **Admin** (or SuperAdmin). Success moves it to `Active`.
- Any other status (already Active/Rejected) → `"This offer is not awaiting approval."`
- Wrong role for the current stage → `status: false` with a message naming the role(s) that can act.

#### Reject offer

```
POST /api/v1/admin/fixed-investments/offers/{offerId}/reject
{ "reason": "Rate is out of policy range." }   // required, min 3 chars
```

Same per-stage role rule as approve. Sets status `Rejected` — terminal, shows in `lastReviewNote`.

#### Edit offer

```
PUT /api/v1/admin/fixed-investments/offers/{offerId}
```

Same body as create. Server enforces: cannot reduce issue size below what's already subscribed. Cannot raise the rate retroactively for existing investments (those are snapshotted at investment-time — the edit only affects future investments).

**Refused while an offer is `PendingComplianceApproval` or `PendingFinalApproval` (added 20 Aug 2026):** an offer mid-approval can't be edited at all — the only actions available on it are Approve or Reject (below). Hide/disable the Edit button on the offer detail page whenever status is one of those two; the API returns `"This offer is awaiting approval and cannot be edited. Use approve or reject instead."` if called anyway.

#### Activate / deactivate

```
PATCH /api/v1/admin/fixed-investments/offers/{offerId}/status

{ "status": "Active" }    // or "Inactive"
```

Deactivating hides the offer from customers immediately. Existing investments are unaffected. Same pipeline restriction as Edit: refused while the offer is `PendingComplianceApproval`/`PendingFinalApproval`, and `status` here only ever accepts `Active` or `Inactive` — it can't be used to set a pipeline state directly.

#### Audit log

```
GET /api/v1/admin/fixed-investments/offers/{offerId}/audit
```

Returns the full change history for the offer, newest first. Each entry has `action` ("Create" / "Update" / "StatusChange"), `actor` (from the `X-Admin-Actor` header at the time), and `beforeJson` / `afterJson` snapshots — render these as a side-by-side diff for ops review.

### Investments — admin read-only

#### Investments under a specific offer

```
GET /api/v1/admin/fixed-investments/offers/{offerId}/investments
```

Returns `{ offer: FixedInvestmentOfferDetail, investments: FixedInvestmentResponse[] }` — the offer alongside every investment placed against it.

#### Investment report (with pagination + filters)

```
GET /api/v1/admin/fixed-investments/reports?from=2026-06-01&to=2026-12-31&status=Active&page=1&pageSize=100
```

Filters:
- `from` / `to` — `YYYY-MM-DD` dates over investment start date. Both optional.
- `status` — `Active` or `Matured`. Optional.
- `page` defaults to 1, `pageSize` defaults to 100 (max 500).

Returns aggregates **over the filtered set, not just the current page**:

```json
{
  "activeCount": 142,
  "failedCount": 1,
  "failedPrincipal": 250000.00,
  "activePrincipal": 18750000.00,
  "activeExpectedInterest": 1453125.00,
  "maturedCount": 38,
  "maturedPrincipal": 4900000.00,
  "maturedPayoutValue": 5247000.00,
  "investments": [ ...paginated rows... ]
}
```

So the top dashboard cards stay accurate even when the table is paginated.

### Retry a failed payout — works in production (SuperAdmin)

```
POST /api/v1/admin/fixed-investments/investments/{investmentId}/retry-payout
```

The ops lever for a `Failed` investment (also accepts an overdue `Active` one). Resets the attempt counter and retries the payout immediately. On success returns the investment as `Matured` with its payout reference; on failure returns `status: false` with the payout error in `message` (and the attempt is recorded). Safe to press repeatedly — payout idempotency guarantees the customer can never be paid twice. Put this button on the Failed-investment row, SuperAdmin only.

### Maturity processing — staging only

```
POST /api/v1/admin/fixed-investments/process-maturities
POST /api/v1/admin/fixed-investments/process-maturities?maturityDate=2026-09-15
```

Manually triggers the maturity job (which otherwise runs every 15 minutes automatically). Useful for QA. **Refused in production** with `403` — the FE should hide this button on prod.

---

## Data shapes

### `FixedInvestmentOfferSummary`

Used in list views.

```ts
{
  id: string,                          // GUID
  productName: string,
  interestRatePercent: number,         // e.g. 12.5 for 12.5% p.a.
  maturityDate: string,                // YYYY-MM-DD
  tenorDays: number,                   // computed: maturity − today
  minimumAmount: number,
  maximumAmount: number,
  issueSize: number,
  subscribedAmount: number,
  remainingAmount: number,             // computed: issue − subscribed
  status: "Inactive" | "Active" | "PendingComplianceApproval" | "PendingFinalApproval" | "Rejected",
  subscriptionCloseDays: number,       // hides from customers this many days before maturity
  withholdingTaxRatePercent: number,
  lastReviewNote: string | null        // latest approval comment or rejection reason
}
```

### `FixedInvestmentOfferDetail`

Used in detail / edit views. Same as summary plus:

```ts
{
  …all summary fields…,
  interestCalculationMethod: "SimpleInterestActual365",
  createdAt: string,                   // ISO timestamp
  updatedAt: string | null
}
```

### `FixedInvestmentResponse`

A single customer investment.

```ts
{
  id: string,
  offerId: string,
  productType: "Personal" | "Sme" | "Corporate",
  reference: string,                   // unique per investment
  productName: string,
  principalAmount: number,
  interestRatePercent: number,         // snapshot at investment time
  tenorDays: number,                   // snapshot
  expectedInterest: number,
  maturityValue: number,               // principal + interest
  startDate: string,                   // YYYY-MM-DD
  maturityDate: string,
  status: "Active" | "Matured" | "Cancelled" | "Failed",
  debitTransactionReference: string | null,
  payoutTransactionReference: string | null,
  createdAt: string,
  maturedAt: string | null,
  // Ops fields — populated on ADMIN endpoints only (always null on customer APIs)
  payoutAttempts: number | null,       // consecutive failed payout attempts
  lastPayoutError: string | null,      // why the last payout attempt failed
  lastPayoutAttemptAt: string | null   // ISO timestamp of the last attempt
}
```

### `FixedInvestmentOfferAuditResponse`

A single audit log entry.

```ts
{
  id: string,
  offerId: string,
  action: "Create" | "Update" | "StatusChange",
  actor: string | null,                // value of X-Admin-Actor header at write-time
  beforeJson: string | null,           // serialised offer state, or null on Create
  afterJson: string | null,            // serialised offer state, or null on Delete
  createdAt: string
}
```

`beforeJson` and `afterJson` are strings of JSON, not nested objects — parse client-side if you want to render a structured diff.

---

## Recommended screens

A reasonable v1 of the admin dashboard:

1. **Offers list** — table with name, rate, tenor, status, subscribed / issue size progress bar, "create offer" button.
2. **Offer create / edit form** — single page, validates client-side against the server rules in the create-offer section above.
3. **Offer detail** — read-only header (name, rate, maturity), tabs for "Investments" (the list below the offer) and "Audit log" (the change history).
4. **Investment report** — paginated table with `from / to / status` filters; aggregate cards at the top (active count, active principal, matured count, matured payout total).
5. **Audit log viewer** — per-offer, newest-first list of changes with side-by-side before/after JSON.
6. **Approvals queue (added 19 Aug 2026)** — offers filtered to `PendingComplianceApproval` / `PendingFinalApproval`, with Approve / Reject buttons and a comment/reason field. Hide the buttons (not just disable) for a logged-in user whose role can't act on that offer's current stage — the backend will 403 either way, but a visibly-disabled button reads as broken. Show `lastReviewNote` so the next approver sees what the previous stage said.

For staging only, add a "Process maturities now" button on the offers list (or under a Settings page). Hide it on production builds.

---

## Things the FE should know

- **Times are in UTC on the wire, but business dates are Africa/Lagos.** Don't render a maturity date as the previous day just because the user's browser is in a different timezone — keep `maturityDate` as a date string, render it raw.
- **Money values are NGN, 2 decimal places.** Render with `Intl.NumberFormat('en-NG', { style: 'currency', currency: 'NGN' })`.
- **Offers cannot be deleted, only deactivated.** This is intentional — the audit trail must survive the offer.
- **A single human user can appear as three rows** in the investments report (Personal + SME + Corporate). Group by `identityId` if you want a unified-customer view, but don't drop the `productType` distinction.

---

## What's coming next (not part of v1)

- **Admin user management — live on staging.** Login, invitations, suspend, password reset, JWT-based audit attribution all reachable at `api-staging.riverly.ng` and documented in the auth section above. Plan + open questions at [docs/admin-user-management-plan.md](admin-user-management-plan.md). Awaiting FE wiring + ops migration before the legacy `X-Admin-Key` path is removed.
- 2FA on admin login (the table is shaped for it; enforcement is v2 of the auth work).
- Bulk export of the investment report to CSV.
- Per-customer view: "show every investment this identity has placed."
- Approval-flow for offer creation (proposer / approver, similar to corporate maker-checker).

Build v1 against the spec above; we'll layer the rest on without breaking the existing endpoints.
