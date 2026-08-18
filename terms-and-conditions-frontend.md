# In-App Terms & Conditions + Privacy Policy — Frontend Integration Guide

**Audience:** Tolu (Personal + Business apps); same contract applies to corporate web.
**Backend status:** live on staging. Endpoints are identical on production once deployed.

The product requirement, in one line: **native, in-app legal screens** — like Google's — where the full text is rendered inside the app (no webview, no external link), the user must **scroll to the bottom before Accept unlocks**, and acceptance is recorded server-side as proof of consent.

There are **three documents**, each versioned and accepted independently through the same endpoints (`type`: `"Terms"` | `"Privacy"` | `"FixedInvestmentTerms"`):

- **Terms & Conditions** and **Privacy Policy** — the signup/login gate. Same screen component rendered twice: terms first, privacy second.
- **FixedInvestmentTerms** — the Fixed Offer Investment product terms. NOT part of the login gate and NOT in the acceptance-status response; show them inside the **invest flow** (e.g. a "Product Terms" screen reachable from the offer detail / review page, same scroll UI). Recording acceptance via the same accept endpoint on the user's first investment is encouraged for evidence but optional.

---

## Why the text comes from the API (don't hardcode it)

- Legal wording changes; a server-side publish updates every installed app instantly — no store release.
- The backend records **who accepted which version when**. That record is the legally meaningful part; the scroll-gate is just the UX that makes it honest.
- When a new version is published, every user is automatically re-prompted on next app open.

## Endpoints

| Endpoint | Auth | Purpose |
|---|---|---|
| `GET /api/v1/terms?type=Terms|Privacy` | **none** | Current document text + version (signup shows this before the user has a token). `type` defaults to `Terms`. |
| `POST /api/v1/terms/accept` | Bearer | Record the caller's acceptance of a document version |
| `GET /api/v1/terms/acceptance` | Bearer | Per-document status: has the caller accepted the latest version of each? |

All standard envelope (`status` / `message` / `data`).

### `GET /api/v1/terms?type=Privacy`
```json
{ "status": true, "data": { "documentType": "Privacy", "version": 3, "content": "# Riverly Privacy Policy…", "publishedAt": "…" } }
```
- `content` is **markdown** — render it natively (flutter_markdown or similar). Headings, bold, lists.
- If no terms are published yet: `status: false`, `"No terms have been published yet."` → skip the screen entirely.
- Cache `content` + `version` locally so the screen opens instantly; refresh in the background.

### `POST /api/v1/terms/accept`
```json
{ "version": 3, "documentType": "Privacy", "channel": "personal-app" }
// documentType: "Terms" (default) | "Privacy"; channel: "personal-app" | "business-app" | "corporate-web"
```
- Send the **version the user actually read** (from the GET you rendered).
- Idempotent — accepting the same version twice is harmless.
- If a newer version was published between render and accept, you'll get `status: false` with *"A newer version of the terms has been published. Please reload…"* → re-fetch, re-show the screen. This guarantees consent is never recorded against wording the user didn't see.

### `GET /api/v1/terms/acceptance`
```json
{ "data": [
  { "documentType": "Terms",   "hasAcceptedLatest": true,  "acceptedVersion": 3, "latestVersion": 3 },
  { "documentType": "Privacy", "hasAcceptedLatest": false, "acceptedVersion": 1, "latestVersion": 2 }
] }
```
Call after login — one entry per document. Any entry with `hasAcceptedLatest: false` → show that document's screen before the app proceeds. (`true` also covers "nothing published yet" — never block on an empty state.)

## The screen (all apps)

1. Full-screen native page, terms rendered from markdown, scrollable.
2. **Accept button disabled until the user scrolls to the bottom** (attach to the scroll controller; when `position >= maxExtent - small tolerance`, enable). If the content fits without scrolling, enable immediately.
3. On Accept → `POST /terms/accept` → continue the flow. On the "newer version" error → reload content, reset the scroll gate.
4. A "Decline" path just exits/backs out — no API call.

## When to show it

- **Signup:** show the screen (anonymous GET) before account creation completes; call `accept` immediately after the user is first authenticated (post-OTP), using the version they read.
- **Login (existing users):** check `GET /terms/acceptance`; if `hasAcceptedLatest` is false, show the screen before the app proceeds. This is how re-acceptance happens automatically whenever legal publishes an update.

## QA checklist (staging)

- [ ] Accept stays disabled until scrolled to bottom; short content enables immediately
- [ ] Accept → `/terms/acceptance` now returns `hasAcceptedLatest: true`
- [ ] Ask backend to publish a new version → next app open re-shows the screen
- [ ] Accept with a stale version → app reloads content instead of erroring
- [ ] No terms published (fresh env) → no screen, no block

---

*Admin side (FYI, not yours): versions are published via `POST /api/v1/admin/terms` with `{ content, documentType }` (SuperAdmin). Publishing is intentionally immutable — corrections are a new version. Terms and Privacy version independently, so republishing one never re-prompts the other.*
