# In-app notifications (the bell): Personal and Business apps

The bell screen lists everything we've told the customer: money in and out, refunds,
business verification updates, investments, and bill payments. It's live on staging now.

- **Staging:** `https://api-staging.riverly.ng`
- **Swagger (staging):** `https://api-staging.riverly.ng/swagger`. Production Swagger is
  switched off on purpose. The endpoints are identical on both.

## Which URL each app uses

| App | Base path | Token |
|---|---|---|
| Riverly (Personal) | `/api/v1/personal/notifications` | the Personal token you use for the rest of the app |
| Riverly Business | `/api/v1/sme/notifications` | the Business token you use for the rest of the app |

Each app only ever sees its own notifications. A Personal notification never appears in
the Business app, and the other way round.

## Endpoints

| What | Method and path |
|---|---|
| List (newest first) | `GET {base}?page=1&pageSize=20&unreadOnly=false` |
| Number for the badge | `GET {base}/unread-count` |
| Mark one as read | `POST {base}/{id}/read` |
| Mark all as read | `POST {base}/read-all` |
| Delete one | `DELETE {base}/{id}` |
| Clear all | `DELETE {base}` |

`pageSize` defaults to 20, and the maximum is 50. No request bodies are needed.

### List: `GET /api/v1/sme/notifications?page=1&pageSize=20`

```json
{
  "status": true,
  "message": "Request completed successfully.",
  "data": {
    "items": [
      {
        "id": "ccf21c20-f82c-4b72-9998-dd97f9b2607e",
        "category": "verification",
        "title": "We received your business verification",
        "body": "Thanks for submitting Inbox Test Ventures. We usually review documents within 1–2 business days.",
        "data": {
          "type": "kyb",
          "status": "pending_review",
          "profile_id": "c6971e6f-572c-4cdf-b5eb-af48ab9b909b"
        },
        "isRead": false,
        "readAt": null,
        "createdAt": "2026-12-23T11:06:39.278158Z"
      }
    ],
    "page": 1,
    "pageSize": 20,
    "totalCount": 1,
    "totalPages": 1,
    "unreadCount": 1
  }
}
```

A transaction item looks like this:

```json
{
  "id": "5d0e…",
  "category": "transaction",
  "title": "Debit alert",
  "body": "₦25,000.00 sent to Chinedu Okafor. Charges: ₦77.95. Balance: ₦74,922.05.",
  "data": {
    "type": "debit",
    "reference": "RVL-TRF-20261112-8F3K2Q",
    "amount": "25000.00",
    "charges": "77.95",
    "currency": "NGN",
    "balance_after": "74922.05",
    "counterparty_name": "Chinedu Okafor"
  },
  "isRead": false,
  "readAt": null,
  "createdAt": "2026-12-23T09:14:00Z"
}
```

- **Display:** show `title` and `body` as they are; the backend writes the text. Use
  `createdAt` (UTC) for the time.
- **Icon:** use `category`, which is one of `transaction`, `investment`, `verification`,
  `bill`, `security` or `general`. Treat any other value as `general`.
- **Tap through:** use `data` (optional). On a transaction, `data.reference` is the reference
  for the receipt or transaction details. On anything else, opening the item is enough.
  `data` can be empty `{}`, and every value in it is a string.

Transaction `data.type` values are `debit`, `credit` and `refund`.

### Badge: `GET {base}/unread-count`

```json
{ "status": true, "message": "Request completed successfully.", "data": { "unreadCount": 3 } }
```

### Mark one as read: `POST {base}/{id}/read`

Returns the item with `"isRead": true`. Calling it on an item that's already read is fine.

```json
{ "status": true, "message": "Notification marked as read.", "data": { "id": "ccf2…", "isRead": true, "readAt": "2026-12-23T11:06:50.71Z", "…": "…" } }
```

### Mark all as read: `POST {base}/read-all`

```json
{ "status": true, "message": "All notifications marked as read.", "data": { "affected": 4, "unreadCount": 0 } }
```

### Delete one: `DELETE {base}/{id}`

Returns the new badge count.

```json
{ "status": true, "message": "Notification deleted.", "data": { "unreadCount": 2 } }
```

### Clear all: `DELETE {base}`

```json
{ "status": true, "message": "All notifications cleared.", "data": { "affected": 6, "unreadCount": 0 } }
```

## Errors

| HTTP | When | Body |
|---|---|---|
| 401 | no token or expired token | refresh, as on every other screen |
| 403 | a token scoped to the other app (a sign-up or identity-wide token just gets an empty list) | `{"status":false,"message":"This token can't open this app's notifications."}` |
| 404 | the id doesn't exist, was already deleted, or belongs to someone else | `{"status":false,"message":"Notification not found.","data":null}` |

On a 404 after a delete or mark-read, remove the item from the list. It's already gone.

## Suggested screen flow

1. **App opens / home screen:** call `GET unread-count` and show the number on the bell.
2. **Bell tapped:** call `GET {base}?page=1`. Load the next page when the user scrolls to
   the end, until `page == totalPages`.
3. **Item tapped:** call `POST {id}/read`, then open the related screen using `data`.
4. **"Mark all as read":** call `POST read-all` and set the badge to 0.
5. **Swipe to delete:** call `DELETE {id}` and use the returned `unreadCount` for the badge.
6. **"Clear all":** call `DELETE {base}`.
7. **Push arrives while the app is open:** call `unread-count` again. The item is already in
   the list.

## Good to know

- **Saved even when push doesn't reach the phone.** Every notification lands in the inbox,
  even if the phone has no push token or the customer switched alerts off in settings. The
  settings only control alerts on the phone.
- **The inbox starts empty.** Notifications sent before 23 Dec 2026 weren't saved, so the
  first items are whatever happens next.
- **Each transaction appears once.** The fee and stamp duty for a transfer are in the same
  item, not separate ones.
- **Delete can't be undone.** A deleted item never comes back.
