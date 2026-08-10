# Riverly mobile: what to add to the Lira chat

Two parts. The first is live in your app today. The second is what the app will
need once we build actions for your product, and is not worth doing before then.

---

# Part 1: fix now

## Handle the `action_result` frame

Nothing in `lib/` references it. The server sends it after every tool the agent
runs, which includes knowledge base lookups and ticket creation, not just
account actions. Your workspace has recorded 17 of these, so the frame is
arriving now and being dropped.

```json
{ "type": "action_result", "tool_name": "create_ticket", "ok": true, "label": "Ticket created" }
```

**Add:** render `label` as a system line in the thread, and a failure state when
`ok` is `false`. Without it a customer approves something and gets no
confirmation that it ran.

---

# Part 2: needed when we build your actions

Lira can call your API during a chat, so a customer can ask about a loan
repayment or a failed transfer and get a real answer, or an action carried out,
inside the conversation. Nothing like that is switched on for you yet.

Neither of the following can fire in your app today. Build them when we build
the actions, not before.

## Handle the `step_up` frame

`support_controller.dart:1487` marks this "not used yet". That is accurate
today: no tool currently enabled for you requires re-authentication. It becomes
required for any action that moves money or changes an account.

Before running such an action, the server sends:

```json
{
  "type": "step_up",
  "pending_id": "pnd_...",
  "tool_name": "<the action>",
  "title": "Confirm it's you",
  "body": "Re-authenticate to continue.",
  "arguments": { }
}
```

**Add:** re-authenticate the customer (PIN, biometric or OTP), have your backend
mint a step-up proof, then send back:

```json
{ "type": "step_up_response", "step_up_token": "..." }
```

A valid token executes the action. If the customer cancels, send the same frame
with no `step_up_token`: the server cancels the parked action and replies with
an `error` frame, rather than leaving it pending.

Without this, the customer asks for the action, sees nothing happen, and it
never runs.

## Act on card buttons that are not confirmations

`respondToCard` returns early unless `card.needsResponse` is true. That is
correct for confirm cards, which you already handle. Buttons on other cards are
drawn but do nothing when tapped.

**Add:** switch on `button.action` for those cards and handle the actions your
app supports. If an action has no screen behind it, do not render the button
rather than showing a dead one.

---

Protocol reference:
<https://docs.liraintelligence.com/platform/customer-support/mobile-frontend>
