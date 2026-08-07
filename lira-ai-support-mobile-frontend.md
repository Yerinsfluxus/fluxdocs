# AI Customer Support (Lira) — Mobile Frontend Guide

**Last updated:** 2026-08-06
**Owner:** Yerins
**Audience:** Mobile (Personal, SME, Corporate)
**Backend status:** live on staging and production
**Status:** final — every open question with Lira is closed. Build against this.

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
| `end` | **Resolves the conversation** — it means "the customer is finished", not "the socket is closing". Send ONLY when the user explicitly ends the chat. To leave the screen, just close the socket. See §4.2. Optional CSAT score 1–5 in `body`. |
| `confirm_response` | Reply to a confirmation card. Include `pending_id` from the card and `approved: true \| false`. |
| `rate` | **Rate the conversation without ending it** — `{"type":"rate","score":5}`. Score 1–5. The thread stays open and the customer keeps chatting. Use this, not `end`. |
| `step_up_response` | Reply to a step-up (re-auth) request. Not used yet — see §7. |

---

## 4. Receiving messages

Every inbound frame is JSON with a `type`. **Ignore types you don't recognise** rather than erroring — more will be added, and an unknown type must never crash the screen.

| Type | What to do |
|---|---|
| `welcome` | Render `body` as the first agent message. |
| `reply_start` | Agent is starting a reply. Create an empty bubble, keyed on `message_id`. |
| `reply_chunk` | Append `body` to the bubble with the matching `message_id`. Carries the same id as `reply_start`. In practice you usually get **one** chunk with the whole reply — see §4.3. |
| `reply_end` | Reply complete. Stop the animation on that bubble. |
| `reply` | A complete reply in one frame, not streamed. Render as a whole message. |
| `typing` | Agent/AI is composing. Show your typing indicator. |
| `status` | Conversation state changed. **This is how a human takeover ends** — `status: "resolved"` arrives the instant a teammate resolves the chat. Show `body`, disable the composer, offer "Start a new chat". Not optional. |
| `history` | Prior messages in `messages[]`, each with `id`, `role`, `body`, `timestamp`, and sometimes `sender_name` / `sender_avatar`. Hydrate the thread. Carries the **open** conversation across devices — see §4.2. |
| `card` | Structured card — see §5. |
| `escalated` | Handed to a human. Tell the user someone is joining. |
| `action_result` | Internal plumbing (e.g. a knowledge-base lookup). Lira's own widget ignores it. **Ignore it** unless you deliberately want to show what the AI is doing mid-turn. |
| `rated` | Your `rate` succeeded — `{conv_id, score, status}`. Mark the widget as rated. |
| `error` | Something went wrong. `body` holds the message, and `code` a machine-readable reason (e.g. `CSAT_ALREADY_RECORDED`, `INVALID_CSAT_SCORE`). |

**Group streaming frames by `message_id`.** Do not assume only one reply streams at a time.

### 4.2 Conversations, history, and how a chat ends

A conversation is always in exactly one of four states. **There is no `closed` state** — that's a ticket status, not a conversation one.

| State | Set when |
|---|---|
| `open` | Created, or reopened from the inbox |
| `pending` | An action chain stopped on a failure |
| `escalated` | Handed to a human teammate |
| `resolved` | Your app sent `end`, a voice call ended, or a teammate resolved it |

On connect, an **open** conversation resumes automatically with its history. A **resolved** one does not — deliberately, so a settled question from weeks ago doesn't come back as stale context.

**Nothing resolves on inactivity. There is no timer.** If a customer's history disappears, something sent `end`.

#### Don't send `end` on teardown

`{"type":"end"}` means *"the customer is finished"*, not *"the socket is closing"*. To leave the chat screen — dismiss, background, network loss — **just close the socket**. Nothing needs to be sent, and the conversation stays open so the customer returns to it.

Send `end` only for an explicit "End chat" action. If you send it on teardown, every visit resolves its own thread and the next launch starts empty.

#### Four behaviours you can build

| You want | Do this |
|---|---|
| Continue where they left off | Connect normally — an open conversation resumes |
| Show past threads | `GET /support/chat/conversations/{orgId}?sessionToken=<token>` |
| Reopen a specific thread | add `&convId=<conv_id>` to the socket URL — works for resolved ones |
| Always start fresh | add `&forceNewCase=true` |

#### When a teammate resolves the chat

Two cases, and you need both:

**App open** — a `status` frame arrives the instant it happens:

```json
{ "type": "status", "status": "resolved",
  "body": "This conversation has been resolved. Thanks for reaching out! Start a new chat if you need more help." }
```

Show `body`, disable the composer, offer "Start a new chat".

**App closed** — the usual case, since teammates resolve after the customer has gone. There's no socket to push to, so the next `welcome` tells you:

```json
"previous_conversation": {
  "conv_id": "conv-22482636-…",
  "status": "resolved",
  "resolved_at": "2026-08-07T14:14:28.555Z",
  "resolution_type": "human",
  "message_count": 4
}
```

`resolution_type` is `human` when a teammate resolved it, `autonomous` when Lira or the customer did.

Show something like *"Your last chat was resolved by our team"* with a tap to reopen via `&convId=`. A blank screen here reads to the customer as lost history — that's the case worth getting right.

#### Ratings (CSAT)

**Rate with the `rate` frame, not `end`.** Rating no longer has to end the conversation:

```json
→ { "type": "rate", "score": 5 }
← { "type": "rated", "conv_id": "conv-9d47fda3-…", "score": 5, "status": "open" }
```

The conversation keeps its status and the customer carries on in the same thread. Verified: after rating, status stayed `open` and the next message was answered normally.

**One rating per conversation.** A second attempt returns an error rather than failing quietly, so you can flip the widget to "rated":

```json
{ "type": "error", "code": "CSAT_ALREADY_RECORDED", "message": "This conversation has already been rated." }
{ "type": "error", "code": "INVALID_CSAT_SCORE",    "message": "CSAT score must be a whole number from 1 to 5. Received \"9\"." }
```

Score must be a whole number 1–5.

`end` still accepts an optional score in `body` for backwards compatibility, but **don't use it** — it resolves the conversation as a side effect. That's what made an earlier rating widget close threads customers hadn't finished with.

The rating isn't echoed back anywhere else; it's for the support team.

### 4.3 Message ids are stable — key on `message_id`

`reply_start`, `reply_end` and `history` all carry the **same** persisted id for a message:

```
reply_start   message_id = msg-48f71b98-5440-490e-a143-ae4fc0f5e406
reply_chunk   message_id = msg-48f71b98-5440-490e-a143-ae4fc0f5e406   ← chunks too
reply_end     message_id = msg-48f71b98-5440-490e-a143-ae4fc0f5e406
history       id         = msg-48f71b98-5440-490e-a143-ae4fc0f5e406
```

**There is no real token-by-token streaming.** The reply is buffered server-side and sent in a burst — a measured reply of 446 characters arrived as a single `reply_chunk`. Still handle multiple chunks (append, don't overwrite), but **if you want a typewriter effect you have to animate it yourself** from the text you receive. Waiting for it to arrive progressively means the bubble sits empty and then snaps to full text.

So key your bubble on `message_id` at `reply_start` and de-duplicate on identity when `history` arrives. **Never match on body text.**

(If Lira's write ever fails, frames go out under an older ephemeral `lira_…` id so the answer still reaches the customer. Treat an unrecognised id as a new message rather than crashing.)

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

- [ ] Cold open shows the `welcome` message without the user typing
- [ ] Replies render; bubble keyed on `message_id` from `reply_start`
- [ ] Reconnect mid-thread does **not** duplicate messages (ids now match — §4.3)
- [ ] Leaving the chat screen does **not** send `end`; reopening still shows the thread
- [ ] Explicit "End chat" sends `end`; a skipped rating sends no body
- [ ] A rating outside 1–5 surfaces the `INVALID_CSAT_SCORE` error rather than failing silently
- [ ] Killing wifi mid-chat and restoring it reconnects without losing the thread
- [ ] Backgrounding past one hour, then returning, still works (session re-mint)
- [ ] Signing in on a second device shows the same conversation
- [ ] A teammate resolving while the app is open disables the composer via the `status` frame
- [ ] A teammate resolving while the app is closed surfaces `previous_conversation` on next launch
- [ ] User with no email on file gets the `400` message, not a crash
- [ ] Debug banner reads `test` on staging builds
- [ ] Unknown frame type does not crash the screen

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
