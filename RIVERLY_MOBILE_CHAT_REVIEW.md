# Riverly mobile: what to add to the Lira chat

Three things are missing in `lib/modules/support/`. The first one blocks
sensitive actions from ever completing.

---

## 1. Handle the `step_up` frame

`support_controller.dart:1487` marks this "not used yet". It is used.

Before Lira runs any action you have asked us to gate behind re-authentication,
the server sends:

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

Right now your app ignores it, so the customer asks for something that needs
re-authentication, sees nothing happen, and the action never runs.

**Add:** on `step_up`, re-authenticate the customer (PIN, biometric or OTP), get
your backend to mint a step-up proof, then send back:

```json
{ "type": "step_up_response", "step_up_token": "..." }
```

A valid token executes the action. If the customer cancels, send the same frame
with no `step_up_token`: the server cancels the parked action and replies with
an `error` frame, which is better than leaving it pending forever.

## 2. Handle the `action_result` frame

Nothing in `lib/` references it. The server sends it after every tool the agent
executes:

```json
{ "type": "action_result", "tool_name": "<the action>", "ok": true, "label": "Done" }
```

**Add:** render `label` as a system line in the thread, and show a failure state
when `ok` is `false`. Without it the customer approves an action and gets no
confirmation that it ran.

## 3. Act on card buttons that are not confirmations

`respondToCard` returns early unless `card.needsResponse` is true, so any button
on a non-confirm card is drawn but does nothing when tapped.

**Add:** switch on `button.action` for those cards and handle the actions your
app supports. If an action has no screen behind it in your app, do not render
the button at all rather than showing a dead one.

---

Protocol reference:
<https://docs.liraintelligence.com/platform/customer-support/mobile-frontend>
