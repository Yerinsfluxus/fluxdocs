# In-App Terms & Conditions — Frontend Integration Guide

**Audience:** Tolu (Personal + Business apps); same contract applies to corporate web.
**Backend status:** live on staging. Endpoints are identical on production once deployed.

The product requirement, in one line: a **native, in-app terms screen** — like Google's — where the full terms text is rendered inside the app (no webview, no external link), the user must **scroll to the bottom before Accept unlocks**, and acceptance is recorded server-side as proof of consent.

---

## Why the text comes from the API (don't hardcode it)

- Legal wording changes; a server-side publish updates every installed app instantly — no store release.
- The backend records **who accepted which version when**. That record is the legally meaningful part; the scroll-gate is just the UX that makes it honest.
- When a new version is published, every user is automatically re-prompted on next app open.

## Endpoints

| Endpoint | Auth | Purpose |
|---|---|---|
| `GET /api/v1/terms` | **none** | Current terms text + version (signup shows this before the user has a token) |
| `POST /api/v1/terms/accept` | Bearer | Record the caller's acceptance of a version |
| `GET /api/v1/terms/acceptance` | Bearer | Has the caller accepted the latest version? |

All standard envelope (`status` / `message` / `data`).

### `GET /api/v1/terms`
```json
{ "status": true, "data": { "version": 3, "content": "# Riverly Terms…", "publishedAt": "…" } }
```
- `content` is **markdown** — render it natively (flutter_markdown or similar). Headings, bold, lists.
- If no terms are published yet: `status: false`, `"No terms have been published yet."` → skip the screen entirely.
- Cache `content` + `version` locally so the screen opens instantly; refresh in the background.

### `POST /api/v1/terms/accept`
```json
{ "version": 3, "channel": "personal-app" }   // channel: "personal-app" | "business-app" | "corporate-web"
```
- Send the **version the user actually read** (from the GET you rendered).
- Idempotent — accepting the same version twice is harmless.
- If a newer version was published between render and accept, you'll get `status: false` with *"A newer version of the terms has been published. Please reload…"* → re-fetch, re-show the screen. This guarantees consent is never recorded against wording the user didn't see.

### `GET /api/v1/terms/acceptance`
```json
{ "data": { "hasAcceptedLatest": false, "acceptedVersion": 2, "latestVersion": 3 } }
```
Call after login. `hasAcceptedLatest: false` → show the terms screen before letting them continue. (`true` also covers "nothing published yet" — never block on an empty state.)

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

*Admin side (FYI, not yours): versions are published via `POST /api/v1/admin/terms` (SuperAdmin). Publishing is intentionally immutable — corrections are a new version.*
