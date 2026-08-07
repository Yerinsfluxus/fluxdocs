# AI Customer Support (Lira) — Mobile Frontend Guide

**Last updated:** 2026-08-06
**Owner:** Yerins
**Audience:** Mobile (Personal, SME, Corporate)
**Backend status:** live on staging

Everything the app needs to build the in-app support chat screen. The backend side is done and deployed.

**Vendor documentation:** https://docs.liraintelligence.com/platform/customer-support/mobile-frontend

Read this doc first. The vendor guide is useful background, but where the two disagree, **this one wins** — it's written against our deployed backend and the protocol the service actually speaks. In particular: ignore their backend/session-minting page entirely (that's ours, and it's done), and note that their code samples have had gaps we've already hit and reported.

---

## How it works in one paragraph

The app asks our backend for a support session. Our backend mints one with Lira and hands back a WebSocket URL. The app opens that socket and exchanges JSON messages with an AI support agent. **You design the chat UI; Lira supplies the message content.** No API key ever ships in the app, and the app never states who the user is — the backend takes identity from the JWT.

```
App ──POST /api/v1/support/session──> Riverly backend ──mint──> Lira
App <──────── wsUrl ─────────────────────┘
App ──────── WebSocket ────────────────────────────────────────> Lira
```

---

## 1. Get a session

```http
POST /api/v1/support/session
Authorization: Bearer <access_token>
```

Optional query param: `?platform=ios` or `?platform=android`. **No request body.**

| Environment | Base URL |
|---|---|
| Staging | `https://api-staging.riverly.ng` |
| Production | `https://api.riverly.ng` |

Response:

```json
{
  "status": true,
  "message": "Support session started.",
  "data": {
    "sessionId": "ssn_4731eb4b8af77861f8d46e18984b76b4",
    "wsUrl": "wss://api.creovine.com/lira/v1/support/chat/ws/org-...?sessionToken=...",
    "restBaseUrl": "https://api.creovine.com/lira/v1/support",
    "token": "eyJ0eXAiOiJsaXJhX3N1cHBvcnRfc2Vzc2lvbiIs...",
    "expiresAt": "2026-08-05T23:32:57Z",
    "mode": "test"
  }
}
```

**`wsUrl` is opaque. Connect to it exactly as returned.** The session token is embedded in its query string and the whole thing runs to roughly 570 characters. Do not parse it, trim it, re-encode it, or rebuild it from parts — you will break the session.

You do not need `token` for the socket; it's already inside `wsUrl`. It's there for the REST endpoints if you ever use them.

### Failure responses

| Case | Status | What to show |
|---|---|---|
| Not signed in / expired token | `401` | Send the user through your normal re-auth path |
| User has no email on file | `400` | Show the returned `message` — it tells them to add an email |
| Lira unavailable | `400` | Show the returned `message`, offer the phone/email support fallback |

Always render the `message` field rather than your own hardcoded string, so we can improve the wording without an app release.

---

## 2. Open the socket

No extra authentication, no headers. The URL carries the session.

**Lira sends a `welcome` frame the moment the socket opens, before the user has typed anything.** Start rendering incoming messages from connect — if you only start listening after the first user message, that greeting is silently dropped and the screen looks broken.

---

## 3. Sending messages

```json
{ "type": "message", "body": "Why is my transfer still pending?" }
```

Other things you can send:

| Type | Purpose |
|---|---|
| `message` | A user message. `body` is the text. |
| `typing` | User is typing. Shows an indicator to human agents in the Lira inbox. Optional but nice. |
| `end` | **Closes the conversation.** Send ONLY on an explicit user action to end the chat — never on screen dismiss or backgrounding, or history is lost next visit. See §4.2. May carry a CSAT score 1–5 in `body`. |
| `confirm_response` | Reply to a confirmation card. Include `pending_id` from the card and `approved: true \| false`. |
| `step_up_response` | Reply to a step-up (re-auth) request. Not used yet — see §7. |

---

## 4. Receiving messages

Every inbound frame is JSON with a `type`. **Ignore types you don't recognise** rather than erroring — more will be added, and an unknown type must never crash the screen.

| Type | What to do |
|---|---|
| `welcome` | Render `body` as the first agent message. |
| `reply_start` | Agent is starting a reply. Create an empty bubble, keyed on `message_id`. |
| `reply_chunk` | Append `body` to the bubble with the matching `message_id`. This is the typing effect. |
| `reply_end` | Reply complete. Stop the animation on that bubble. |
| `reply` | A complete reply in one frame, not streamed. Render as a whole message. |
| `typing` | Agent/AI is composing. Show your typing indicator. |
| `status` | Conversation state changed (`status` field). Useful for "connecting to an agent" banners. |
| `history` | Prior messages in `messages[]`, each with `id`, `role`, `body`, `timestamp`, and sometimes `sender_name` / `sender_avatar`. Hydrate the thread. Carries the **open** conversation across devices — see §4.2. |
| `card` | Structured card — see §5. |
| `escalated` | Handed to a human. Tell the user someone is joining. |
| `action_result` | Emitted when the agent completed an action on the customer's behalf. Safe to ignore for now — nothing in Riverly triggers actions yet. |
| `error` | Something went wrong. `body` holds the message. |

**Group streaming frames by `message_id`.** Do not assume only one reply streams at a time.

### 4.2 History only resumes the OPEN conversation

Correcting something I wrote earlier: history does **not** carry a customer's whole support history. On connect, the server looks for the customer's **open** conversation and hydrates that one. If there isn't one, you get a brand new empty thread.

So a customer who chatted yesterday and returns today sees nothing — if yesterday's conversation was closed.

**What closes a conversation: you sending `{"type":"end"}`.** Send it *only* when the user explicitly ends the chat — a "Close chat" or "End conversation" action. **Do not send it when the screen is dismissed, popped, or backgrounded.** If you do, every visit closes its own thread and no one ever sees prior history.

Two things you can use:

**Ratings (CSAT) are saved — keep sending them.** A score in the `end` frame's `body` is stored on the conversation (`csat_score`) for the support team. It is not echoed back to the app, so you can't read it again — send and forget.

The score must parse to an integer **1–5**. Anything else — `0`, `6`, `"good"`, empty — is **silently discarded**: the conversation still closes, no rating is recorded, and you get no error. So only send `end` with a body once the user has actually picked a rating; send a bare `end` if they skip it.

**Resume a specific conversation** — add `convId` to the WebSocket URL:

```
wss://.../support/chat/ws/{orgId}?sessionToken=...&convId=conv-1be79430-...
```

This works even for a **closed** conversation — the resume path checks the customer, channel and environment but not status. So keep the last `conv_id` (it arrives on `status` frames) and pass it on reconnect if you want continuity.

**List past conversations** — for a proper "previous chats" screen:

```
GET https://api.creovine.com/lira/v1/support/chat/conversations/{orgId}?sessionToken=<token>
```

Use the `token` from `/api/v1/support/session`. Returns conversations with `conv_id`, `status` and `updated_at`. Verified working. Pair it with `convId` above to let a user reopen an old thread.

### Streamed ids and history ids are different — don't try to match them

A live reply and the same message in `history` carry **different identifiers**. Verified against staging:

```
live stream   message_id = lira_1786108671984_1                    ← ephemeral, timestamp-based
history       id         = msg-b7b087c8-1780-4b50-8839-599e51605a65 ← persisted UUID
```

So a message you rendered while streaming will reappear from `history` under an id you've never seen. Matching them up is not possible today.

**Treat `history` as authoritative and rebuild the thread from it**, rather than merging it into what you already have by id. Merging by id produces duplicate bubbles; merging by body text is fragile.

This matters because `history` arrives more often than you'd expect — it's sent on connect, and you reconnect whenever a session expires or the socket drops. Reported to Lira; if they align the ids this section goes away and merging becomes safe.

---

## 5. Cards

`card` frames render structured UI rather than plain text — used for things like a raised support ticket, or a confirmation the user must approve.

```json
{
  "type": "card",
  "kind": "ticket",
  "title": "Ticket created",
  "fields": [{ "label": "Reference", "value": "TCK-1043" }],
  "badge": { "text": "Open", "tone": "info" },
  "buttons": [{ "label": "Approve", "action": "approve", "style": "primary" }]
}
```

- `badge.tone` is one of `success | warning | error | info | neutral`.
- `button.style` is one of `primary | secondary | danger`.
- When the user taps a button on a confirmation card, reply with `confirm_response` carrying that card's `pending_id` and `approved`.

Minimum viable version: render `title`, `fields` and `badge`. You can add buttons later — nothing today requires user approval.

---

## 6. Sessions expire — plan for it

**Sessions last one hour** (`expiresAt`). They also die if the socket drops on a network change, backgrounding, or a tunnel switch.

Call `POST /api/v1/support/session` again and reconnect with the new `wsUrl`. **Do not fetch a session once at login and hold it** — it will be dead by the time most users open support.

Suggested handling:

- Socket closes unexpectedly → re-mint and reconnect, with backoff. Don't hammer it.
- `expiresAt` approaching while the chat is open → re-mint quietly in the background.
- Re-minting is cheap and conversation history is preserved server-side, so a reconnect does not lose the thread.

---

## 7. The `mode` field

`mode` is `"test"` or `"live"`, decided by which key the backend environment holds. Staging is always `test`; production is `live` once we go live.

Put a small debug banner in internal builds. **If a staging build ever reports `"live"`, stop and tell me immediately** — it means test conversations are landing in the real customer inbox and being billed against the production plan.

Do not show this banner in release builds.

**Naming note.** The Lira dashboard calls these environments **Sandbox** and **Production**. The API still returns `"test"` and `"live"`, and the key prefixes are still `lira_sk_test_` / `lira_sk_live_`. Same two environments, two vocabularies — don't go looking for a "test" toggle in the dashboard. Code against the API values.

---

## 8. Things that will bite you

- **Don't rebuild `wsUrl`.** Covered above, but it's the single most likely mistake.
- **Don't put any Lira key in the app.** There is no key for mobile. If you find yourself needing one, something is wrong — tell me.
- **Don't send the user's email, name or product in any message.** The backend already signed all of it into the session. Anything the app claims about identity is ignored, by design.
- **Don't call `/api/v1/personal/chat`.** That's an old in-house chat system, now deprecated and being deleted. It is not Lira.
- **Don't cache a session across app launches.** Mint fresh.
- **Don't crash on unknown frame types.** Ignore and move on.

---

## 9. What the AI knows

From the session alone: the user's name, email, that they're verified, and which product they're on (Personal / SME / Corporate). It greets them by name and answers in the right product frame.

It does **not** yet know balances, transactions or account specifics — that needs a server-side integration we haven't built. Today it answers questions about how things work, and escalates anything touching a specific customer's money to a human.

So: don't build UI that implies the AI can look up a transaction. It can't, yet.

---

## 10. Testing checklist

- [ ] Cold open on the support screen shows the `welcome` message without the user typing
- [ ] Replies stream in rather than appearing all at once
- [ ] Killing wifi mid-chat and restoring it reconnects without losing the thread
- [ ] Leaving the app backgrounded past one hour, then returning, still works
- [ ] Signing in on a second device shows the same conversation history
- [ ] A user with no email on file gets the `400` message, not a crash
- [ ] Debug banner reads `test` on staging builds
- [ ] Unknown message type does not crash the screen

---

## 11. Open questions

Send these back to me rather than guessing:

1. Do you want the chat entered from a floating button, the profile/help screen, or both?
2. Should the support screen be reachable when signed out? Right now it can't be — the endpoint needs a JWT. If we want anonymous pre-login support that's a separate piece of work.
3. Do you want unread-message badging when a human replies after the user leaves the screen? That needs push, which is extra work on both sides.

---

## 12. Voice calls — optional, later

> **Currently disabled on our workspace.** I tested it: the voice socket closes immediately with `4004 Voice not enabled`. Someone has to switch it on in the Lira dashboard (Settings → Support → Channels → Voice) before any of this works. **Don't start building until I confirm it's on.**

The same session you already mint also opens a voice call — a mic button, streaming audio, the AI answering out loud, grounded in the same knowledge base. **No backend change needed**, no new endpoint, no extra credential.

### Connecting

A *separate* socket from the chat one, reusing the same `token` from `/support/session`:

```
wss://api.creovine.com/lira/v1/support/chat/voice/{orgId}?sessionToken=<token>
```

You'll need `orgId` for this URL — it isn't in the session response today. Ask me and I'll add it rather than hardcoding it.

### Audio format

Capture and playback run at **different sample rates**. Getting this wrong produces audio that sounds chipmunked or slowed, which is a confusing thing to debug.

| Direction | Format |
|---|---|
| Mic → Lira | PCM **16 kHz**, 16-bit signed, mono, little-endian |
| Lira → app | PCM **24 kHz**, 16-bit signed, mono, little-endian |

Send continuously in small chunks of roughly 20–100 ms. Do not buffer a whole utterance and send it in one go — it breaks interruption handling and makes the call feel dead.

Platform capture:

- **iOS** — `AVAudioEngine` with an `AVAudioFormat` of 16 kHz, 1 channel, Int16
- **Android** — `AudioRecord` at 16 kHz, `ENCODING_PCM_16BIT`, mono, `VOICE_COMMUNICATION` source
- **Flutter / React Native** — any mic-stream package yielding raw PCM16 frames

### Events

App → Lira: raw binary PCM frames for mic audio, plus these JSON control frames:

```json
{ "action": "confirm_response", "action_id": "…", "approved": true }
{ "action": "end_call" }
```

Note these use `action`, not `type` like the chat socket. Easy to get wrong.

Lira → app:

| Event | What to do |
|---|---|
| `call_started` | Call is live. Carries `session_id`, `logical_call_id`, `conversation_id`. |
| `transcript` | Live captions, `{ role, text }`. Render if you want on-screen text. |
| `interruption` | The user talked over the AI. **Stop playback immediately** — this is what makes it feel like a conversation instead of a recording. |
| `confirm` | Approval needed before an action. Reply with `confirm_response`. |
| `call_ended` | Tear down audio and UI. |
| `error` | Call failed. |

### Why it matters for the inbox

A call **continues the customer's existing conversation** rather than starting a new one. Someone who chats in the morning and calls in the afternoon is one thread for our support team, not two disconnected records. So don't create a separate "call history" surface in the app — it's the same conversation.

---

## 13. Reference links

| What | Link |
|---|---|
| Mobile frontend guide (the one for you) | https://docs.liraintelligence.com/platform/customer-support/mobile-frontend |
| Voice on mobile | https://docs.liraintelligence.com/platform/customer-support/mobile-frontend#voice |
| Test vs live mode — explains the `mode` field | https://docs.liraintelligence.com/platform/customer-support/test-and-live-mode |
| SDKs | https://docs.liraintelligence.com/platform/customer-support/sdks |
| REST API reference | https://docs.liraintelligence.com/platform/customer-support/api-reference |
| Troubleshooting | https://docs.liraintelligence.com/platform/customer-support/integration-guides/troubleshooting |

Two pages you can safely skip: **mobile-backend** and **widget**. The first is the session-minting endpoint, which is ours and already built. The second is the web chat widget for the corporate portal — that's Sarah's, and it works completely differently (script tag and publishable key, no WebSocket).

Anything the vendor docs don't answer, ask me rather than the vendor — several of their pages have been corrected off the back of our integration and may still be behind.
