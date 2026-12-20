# Smile ID identity check: Personal app guide

**For:** the Personal mobile app (Flutter)
**Status:** live on **staging**, tested end to end on 20 Dec 2026. Not on production yet.
**Replaces:** the Dojah BVN + selfie steps in Personal onboarding.

---

## How it works

1. The customer types their BVN.
2. The app asks our server for a **Smile token**.
3. The app opens the **Smile SDK** with that token. The SDK takes the selfie and sends it straight to Smile.
4. Smile checks the selfie against the BVN photo and sends the result to **our server**. This usually takes a few seconds and almost always less than a minute.
5. Meanwhile the app **polls our server** every few seconds and shows a waiting screen until the result arrives.

The app never talks to Smile about the result. It only asks our server.

---

## Step 1: Get a Smile token

`POST https://api-staging.riverly.ng/api/v1/identity/kyc/smile/token`

Header: `Authorization: Bearer <identity access token>`

Request:

```json
{
  "bvn": "00000000000",
  "sandboxOutcome": "clear"
}
```

- `bvn`: required, exactly 11 digits.
- `sandboxOutcome`: **staging only**, optional. Picks which result Smile's test system returns. Production ignores it. See the list at the bottom.

Success:

```json
{
  "status": true,
  "message": "Request completed successfully.",
  "data": {
    "token": "eyJhbGciOi...",
    "expiresInSeconds": 900,
    "jobType": "biometric_kyc",
    "referenceId": "7c0b13a2-3d1b-4662-83f7-be9269998d6d_Personal",
    "attemptId": "4208c7bf-2d62-4e6e-bffb-482a3c14a590"
  }
}
```

- `token`: pass it to the Smile SDK.
- `expiresInSeconds`: the token lasts 15 minutes. If it expires before the selfie is taken, call this endpoint again with the same BVN and you get a fresh one (it counts as the same attempt).
- `jobType`: pass to the SDK as the job/product type.
- `referenceId`: **keep this**. You need it for polling in Step 3.

When the server says no, `status` is `false`. Show `message` to the customer as it is:

| When | `message` |
|---|---|
| Customer already verified | `Your identity is already verified.` |
| Phone/email not verified yet | `Please verify your email or phone before continuing.` |
| BVN belongs to another Riverly account (production only) | `This BVN is already linked to another Riverly account.` |
| More than 5 attempts in 24 hours (HTTP **429**) | `You've reached today's limit for identity checks. Please try again tomorrow or contact support.` |
| Smile unreachable / not set up | `We couldn't start identity verification. Please try again.` or `Identity verification is not available right now. Please try again later.` |

---

## Step 2: Open the Smile SDK

Open the SDK with the `token` from Step 1. The SDK handles the camera, the liveness photos and the upload to Smile.

When the SDK reports it has submitted, go straight to Step 3. Do **not** use any result the SDK shows as the final answer. Our server's answer is the one that counts.

---

## Step 3: Poll for the result

`GET https://api-staging.riverly.ng/api/v1/identity/liveness/verify/{referenceId}`

Header: `Authorization: Bearer <identity access token>`

Call it every **3–5 seconds**. Read `data.verificationStatus` and do what the table says.

| `verificationStatus` | What it means | What the app does |
|---|---|---|
| `processing` | Smile hasn't sent the result yet. Normal for the first few seconds. | Show a waiting screen ("Checking your details…") and keep polling. |
| `verified` | Passed. | Stop polling and move to the next onboarding step. |
| `in_review` | Smile wants a person to look at it. | Stop polling. Show `message`. Don't offer a retry. |
| `failed` | Didn't pass. | Stop polling. Show `message`. If `canRetry` is `true`, offer "Try again" (back to Step 1). |
| `error` | Something went wrong at Smile, or the selfie couldn't be used. | Stop polling. Show `message`. If `canRetry` is `true`, offer "Try again". |

If it's still `processing` after **2 minutes**, stop polling and tell the customer to check back shortly. The result is saved when it arrives, so the next poll will have it.

### Real responses from staging (20 Dec 2026)

**Still processing** (right after the selfie was sent):

```json
{
  "status": true,
  "message": "We're still checking your details. This usually takes less than a minute.",
  "data": {
    "referenceId": "c98bfcb9-12bc-4db5-9377-6d9c90e1f0bf_Personal",
    "verificationStatus": "processing",
    "kycStatus": "Pending",
    "firstName": "Smile",
    "lastName": "Fail",
    "reason": null,
    "canRetry": null
  }
}
```

**Verified:**

```json
{
  "status": true,
  "message": "Identity verified.",
  "data": {
    "referenceId": "7c0b13a2-3d1b-4662-83f7-be9269998d6d_Personal",
    "verificationStatus": "verified",
    "kycStatus": "Pending",
    "firstName": "Smile",
    "lastName": "Test",
    "reason": null,
    "canRetry": null
  }
}
```

**Failed (selfie didn't match):**

```json
{
  "status": false,
  "message": "Your selfie didn't match the photo on your BVN. Please try again in good light.",
  "data": {
    "referenceId": "c98bfcb9-12bc-4db5-9377-6d9c90e1f0bf_Personal",
    "verificationStatus": "failed",
    "kycStatus": "Pending",
    "firstName": "Smile",
    "lastName": "Fail",
    "reason": "face_verification_failed",
    "canRetry": true
  }
}
```

Notes:
- Top-level `status` is `false` for `failed` and `error`, so a check that only reads `status` never treats a failed customer as verified.
- `kycStatus` stays `Pending` after a pass. That's expected: the rest of onboarding happens after this step. Route on `verificationStatus`, not `kycStatus`.
- Always show `message` as it is. It's written for customers.

### All failure messages

| `reason` | `message` | `canRetry` |
|---|---|---|
| `face_verification_failed` | Your selfie didn't match the photo on your BVN. Please try again in good light. | true |
| `identifier_not_found` | We couldn't find that BVN. Please check the number and try again. | true |
| `spoof_detected` | We couldn't confirm a live selfie. Please try again without glasses, masks or screens. | true |
| `bvn_already_linked` | This BVN is already linked to another Riverly account. | false |
| `image_unavailable_or_invalid` | We couldn't use that selfie. Please try again in good light. | true |
| `image_unavailable_or_invalid` (BVN has no photo) | Your BVN record has no photo we can compare against. Please contact support. | false |
| anything else (`failed`) | We couldn't verify your identity. Please contact support. | false |
| anything else (`error`) | Verification is temporarily unavailable. Please try again shortly. | true |

---

## Testing on staging

Use BVN `00000000000` and set `sandboxOutcome` in Step 1 to get each result:

| `sandboxOutcome` | Result you'll see |
|---|---|
| `clear` (default) | `verified` |
| `face_verification_failed` | `failed`, retry allowed |
| `spoof_detected` | `failed`, retry allowed |
| `identifier_not_found` | `failed`, retry allowed |
| `high_risk` | `failed` |
| `medium_risk` | `in_review` |
| `image_unusable` | `error`, retry allowed |
| `no_authority_photo` | `error`, contact support |
| `service_unavailable` | `error`, retry allowed |
| `internal_error` | `error`, retry allowed |

On staging the selfie itself doesn't matter. Smile's test system returns whatever `sandboxOutcome` says.

`clear` and `face_verification_failed` were run end to end on 20 Dec 2026. The other rows follow Smile's sandbox documentation and haven't each been run yet. If one behaves differently, tell the backend team.

Limits: 5 attempts per customer per 24 hours.
