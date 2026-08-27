# Information Security Monitoring — Admin Dashboard Guide

**Audience:** Sarah — admin dashboard
**Backend status:** live on staging (27 Aug 2026). Production once the usual rollout happens.

Femi's ticket: give admins one place to see security/incident signal across Riverly's systems, filter by date, download for reports, and visually spot anomalies. This is a **read-only** feed — no actions to take from this screen (unlike the fixed-investment approvals queue).

---

## Concept

One unified, chronological **security event feed**, merged from 5 sources behind the scenes:

| Source | What it is |
|---|---|
| `GuardDuty` | AWS threat detection — compromised credentials, crypto-mining, unusual API activity |
| `CloudTrail` | Sensitive AWS account changes — IAM/access-key changes, security-group opened to the internet, secret writes, console logins, audit-trail tampering |
| `AdminAccount` | Our own admin login / lockout / invite / password-reset activity |
| `EmailDelivery` | Customer emails that bounced or were marked spam |
| `PayoutFailure` | Fixed-investment payouts that failed or are retrying |

You don't need to know the details of each — the API gives you one flat list with a `source` tag per event so you can filter/color-code by it.

## Endpoints

```
GET /api/v1/admin/security/events?from=2026-08-01T00:00:00Z&to=2026-08-27T23:59:59Z&source=GuardDuty&page=1&pageSize=100
GET /api/v1/admin/security/events/export?from=...&to=...&source=...
```

- `from` / `to` — **required**, ISO 8601. Max span **90 days** per call — for a wider report, page through in chunks or use the export endpoint per-window.
- `source` — optional. One of `GuardDuty`, `CloudTrail`, `AdminAccount`, `EmailDelivery`, `PayoutFailure`. Omit for everything.
- `page` / `pageSize` — default 1 / 100, max 500.
- Auth: any signed-in admin (no elevated role needed — this is a view-only screen).
- `/export` returns a **CSV file download** (`Content-Type: text/csv`), same filters, capped at 5000 rows, no pagination.

### Response shape (`/events`)

```json
{
  "status": true,
  "message": "Security events retrieved.",
  "data": {
    "totalCount": 42,
    "countBySeverity": { "Critical": 1, "High": 5, "Medium": 12, "Low": 20, "Info": 4 },
    "countBySource": { "GuardDuty": 2, "CloudTrail": 8, "AdminAccount": 6, "EmailDelivery": 20, "PayoutFailure": 6 },
    "events": [
      {
        "source": "GuardDuty",
        "severity": "High",
        "title": "UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration",
        "detail": "Backdoor:EC2/C&CActivity.B — EC2 instance is querying...",
        "occurredAt": "2026-08-27T14:02:11Z",
        "reference": "8ab61a2d1f9c4e3fa0b7c8e2f1a5d6e7"
      }
    ],
    "sourceErrors": []
  }
}
```

- **`countBySeverity`** and **`countBySource`** are computed over the **whole filtered range**, not just the current page — use these for the "at a glance" summary tiles/chart, same pattern as the investment report's aggregate cards.
- **`sourceErrors`** — non-empty when one of the 5 sources couldn't be reached this call (e.g. an AWS hiccup). The OTHER sources still return normally — **never blank the whole dashboard because of this**; show a small "GuardDuty temporarily unavailable" banner instead and let the rest of the page render. This is deliberate partial-failure design, not a bug to work around.

## Severity levels

`Critical` > `High` > `Medium` > `Low` > `Info`. Suggested treatment:
- **Critical** — red, top of any "needs attention" view. Examples: a payout that failed permanently (customer not paid), an AWS audit trail being tampered with, a security group opened to the whole internet.
- **High** — amber/orange. Examples: GuardDuty medium-severity findings, an admin account locked out (possible brute force), an IAM access key created.
- **Medium/Low/Info** — routine activity, still worth showing but not alarming. Most `EmailDelivery` bounces and `AdminAccount` logins land here.

## Recommended screens

1. **Summary bar** — 4-5 tiles using `countBySeverity`/`countBySource` for the selected date range (default last 7 days). This is the "spot anomalies at a glance" requirement — a spike in any tile is the visual cue.
2. **Event feed/table** — paginated, newest first (already sorted by `occurredAt` desc from the API). Columns: severity badge, source tag, title, detail, time. Filters: date range picker, source dropdown.
3. **Download button** — hits `/export` with the current filters, triggers the CSV file save.
4. A simple **time-series chart** (events per day, stacked by severity) over the selected range is the easiest way to satisfy "visually detect anomalies" — a day with an unusual spike stands out immediately. Not required for v1 but strongly recommended if you have chart components handy.

## Things to know

- This is a **v1 scope**, not the final word — a few things are deliberately out for now (real-time push vs. refresh-on-demand, CloudWatch alarm history, customer-app login-failure signals). See the backend implementation notes if you want the full reasoning; ask Yerins if you want any of those pulled forward.
- `reference` is the source system's own id (finding id / event id / db row id) — not clickable to anything yet, just there for support to cross-reference if needed.
- Times are UTC on the wire — render in the admin's local time, same convention as everywhere else in the dashboard.
