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
GET /api/v1/admin/security/events?from=2026-08-01T00:00:00Z&to=2026-08-27T23:59:59Z&source=GuardDuty&minSeverity=High&page=1&pageSize=100
GET /api/v1/admin/security/events/export?from=...&to=...&source=...&minSeverity=...
```

- `from` / `to` — **required**, ISO 8601. Max span **90 days** per call — for a wider report, page through in chunks or use the export endpoint per-window.
- `source` — optional. One of `GuardDuty`, `CloudTrail`, `AdminAccount`, `EmailDelivery`, `PayoutFailure`. Omit for everything.
- `minSeverity` — optional, added 27 Aug 2026. One of `Info`, `Low`, `Medium`, `High`, `Critical`. **"At least this severity"** — `minSeverity=High` returns High + Critical, not an exact match. A good filter chip set: "All", "High & above", "Critical only".
- `page` / `pageSize` — default 1 / 100, max 500.
- Auth: any signed-in admin (no elevated role needed — this is a view-only screen).
- `/export` returns a **CSV file download** (`Content-Type: text/csv`), same filters (including `minSeverity`), capped at 5000 rows, no pagination. Also sets two response headers (added 28 Aug 2026, see §Answers to your questions below): `X-Total-Count` and `X-Truncated`.
- Repeated identical calls within ~90 seconds are served from a short server-side cache (the AWS-backed sources are the expensive part) — no client-side action needed, just know a rapid double-click on "refresh" won't double the AWS cost/latency.

### Response shape (`/events`)

```json
{
  "status": true,
  "message": "Security events retrieved.",
  "data": {
    "totalCount": 42,
    "countBySeverity": { "Critical": 1, "High": 5, "Medium": 12, "Low": 20, "Info": 4 },
    "countBySource": { "GuardDuty": 2, "CloudTrail": 8, "AdminAccount": 6, "EmailDelivery": 20, "PayoutFailure": 6 },
    "countByDay": {
      "2026-08-26": { "High": 1, "Medium": 3, "Low": 5 },
      "2026-08-27": { "Critical": 1, "High": 4, "Medium": 9, "Low": 15, "Info": 4 }
    },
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

- **`countBySeverity`**, **`countBySource`**, and **`countByDay`** are all computed over the **whole filtered range**, not just the current page — use these for the "at a glance" summary tiles and the anomaly chart, same pattern as the investment report's aggregate cards. A day with zero events for a severity is simply **absent from that day's inner object** (not present as `0`) — same convention as `countBySource` below.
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

## Answers to your questions (28 Aug 2026)

**1. `countByDay` — shipped.** Above. Bucketed by **Africa/Lagos calendar day**, not UTC — an event at `2026-08-27T23:30:00Z` lands in the `"2026-08-28"` bucket (that's `00:30` Lagos), matching what the table beneath the chart will show. This was a real gap before today, not a documentation miss — thanks for catching it precisely.

**2. `sourceErrors` shape — confirmed, string form:**
```json
"sourceErrors": ["GuardDuty: request timed out"]
```
Always `"{Source}: {message}"` where `Source` is exactly one of the 5 enum names (`GuardDuty`, `CloudTrail`, `AdminAccount`, `EmailDelivery`, `PayoutFailure`) — split on the **first** colon only, since the message half can itself contain one (e.g. `"EmailDelivery: connection refused: timeout after 30s"`).

**3. `Content-Disposition` CORS exposure — fixed.** The CORS policy now sends `Access-Control-Expose-Headers` for `Content-Disposition`, `X-Total-Count`, and `X-Truncated` (see #4). Use our filename directly now. **Separately** — your dashboard's actual origin isn't in our hardcoded CORS allow-list (`WithOrigins` in `Program.cs`) unless it's proxying same-origin. If you're calling `api-staging.riverly.ng` directly from the browser (not through a same-origin proxy) and this was blocking you, tell Yerins your exact Vercel/prod URL and we'll add it — don't want you silently working around a missing origin.

**4. Truncation signal — added, as headers on `/export`:**
```
X-Total-Count: 6234
X-Truncated: true
```
`X-Total-Count` is the count over the whole filtered range (matches `/events`' `totalCount` for the same filters); `X-Truncated` is `true`/`false`. No more racing two separate calls — one response now tells you everything. (Needs `Access-Control-Expose-Headers`, see #3 — both ship together.)

**5. `countBySource` when `source` is set — confirmed, narrowed.** Only the requested source is even fetched, so the dictionary contains **only that one key** — the other four are **absent entirely, not present as `0`**. Same absent-vs-zero convention now applies to `countByDay`'s inner severity objects (see above) — treat "key missing" as "count is zero" everywhere in this response, don't rely on every key always being present.

**6. `from`/`to` bounds — confirmed, `to` is inclusive:**
- Yes, `to` is inclusive across all 5 sources. (One of them — `AdminAccount`, backed by CloudWatch Logs — has an AWS API that's exclusive of the end boundary by default; we found and fixed this today so all 5 sources agree at the same instant. Sending the last whole second of the day, like you already do, was never actually at risk either way — this only mattered at millisecond precision — but now it's correct by construction, not by lucky rounding.)
- Yes, the 90-day cap is checked as elapsed duration between `from` and `to`, and your "1 Aug → 29 Oct inclusive calendar days = 90" framing passes: that span is 89d 23h 59m 59s of actual duration, which is `< 90.0` days, so it's accepted. A span of exactly `90.0 × 24h` also still passes (strictly `>` is what rejects, not `>=`) — so your boundary math and ours agree.

## Things to know

- This is a **v1 scope**, not the final word — a few things are deliberately out for now (CloudWatch alarm history, customer-app login-failure signals). See the backend implementation notes if you want the full reasoning; ask Yerins if you want any of those pulled forward.
- `reference` is the source system's own id (finding id / event id / db row id) — not clickable to anything yet, just there for support to cross-reference if needed.
- Times are UTC on the wire — render in the admin's local time, same convention as everywhere else in the dashboard.
- **Proactive alerting now exists alongside this screen (added 27 Aug 2026):** a background job polls the same feed every 15 minutes and emails ops when a Critical event appears, or when any one source has been unreachable for 3 polls in a row (~45 min). This dashboard is still the place to actually *investigate* — the email just means someone gets pinged without having to keep the tab open.
