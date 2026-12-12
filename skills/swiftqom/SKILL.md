---
name: swiftqom
description: Integrate SwiftQom SMS into an application. Send single or bulk SMS, check delivery status, read the credit balance and receive signed delivery callbacks through the SwiftQom developer API. Use whenever code sends SMS through SwiftQom, calls swiftqom.io/api/dev/api/v1, handles a SwiftQom API error, or receives a Cloudflare 403 "Just a moment" page from swiftqom.io.
---

# SwiftQom SMS API

SwiftQom is a bulk SMS service. This skill is the complete reference for its developer API.
Follow it exactly: do not guess endpoints, field names or headers, and do not copy the shape of
other SMS providers.

## Rules

1. **Server side only.** Never call the API from a browser or a mobile app: the key would be public.
2. **The key comes from the environment.** Read it from `SWIFTQOM_API_KEY`. Never hard-code it, log
   it or invent one. If the user has no key, tell them to create it in SwiftQom: open the project,
   Settings, then the tab "API keys and webhooks". A key is 64 characters and starts with `SWQ`.
3. **Base URL:** `https://swiftqom.io/api/dev/api/v1`. The word `api` appears twice. That is
   correct; do not "fix" it.
4. **Headers on every request:** `x-api-key: <key>` (no `Bearer`, no `Authorization` header),
   `Accept: application/json`, and a `User-Agent` that names the application, for example
   `AcmeShop/1.0 (+https://acme.example)`. Add `Content-Type: application/json` to every `POST`.
5. **Phone numbers are 12 digits:** country code then number, no `+`, no spaces, no leading zero.
   Rwanda: `250788123456`. Convert what the user stores (`+250 788 123 456`, `0788123456`) before
   sending. If the country of a local number is unknown, ask.
6. **Never retry a send automatically** after a timeout, a network error, a `500` or a `504`. Sends
   have no idempotency key: the message may already be accepted and charged, and a retry sends it
   again. Report the failure instead. Retrying is safe only when the request never reached the API:
   `429`, and the Cloudflare challenge described below.
7. **Timeouts:** allow 60 seconds for `send_sms` and 75 seconds for `send_bulk_sms`. Reads answer in
   a few seconds.
8. **Check the key for free first.** `GET /sender_id` and `GET /balance/send-sms/RW` cost nothing.
   Use them to prove the key and the network path before sending a real SMS.
9. **A `200` from a send means accepted and charged, not delivered.** Store the `message_id`.
10. **Features that do not exist:** scheduling, an idempotency key, template variables, a
    per-request callback URL. Do not send fields for them.

## Endpoints

### List sender IDs: `GET /sender_id`

No parameters. Lists the approved sender IDs of the account, then the shared default `SWIFTQOM`.

```json
{ "status": 200, "data": [ { "sender_id": "myshop" }, { "sender_id": "SWIFTQOM" } ] }
```

`204` with an empty body means the account has no approved sender ID yet. `SWIFTQOM` can still be
used. Do not parse the body of a `204`.

### Check balance: `GET /balance/{feature_id}/{country_code}`

`feature_id` is `send-sms`. `country_code` is two letters, for example `RW`.

```json
{ "status": 200, "message": "success", "data": { "credit": 1250, "type": "SEND-SMS" } }
```

One credit sends one SMS of up to 160 characters. Credits are kept per country.

### Send one SMS: `POST /send_sms`

```json
{ "phone": "250788123456", "sender_id": "SWIFTQOM", "message": "Your order is ready." }
```

| Field | Rule |
|---|---|
| `phone` | required, 12 digits |
| `sender_id` | required, an approved sender ID or `SWIFTQOM`, 3 to 11 letters, digits, spaces, `-` or `_`, case-insensitive |
| `message` | required; each 160 characters, rounded up, cost one credit |

```json
{ "status": 200, "message": "success", "message_id": "0193b8a4-6f1e-7c52-9d3a-2b7e4c1f8a90" }
```

### Send bulk SMS: `POST /send_bulk_sms`

```json
{
  "sender_id": "SWIFTQOM",
  "message": "Our shop is open again from Monday.",
  "recipients": [
    { "phone": "250788123456" },
    { "phone": "250722123456", "message": "Hello Aline, our shop is open again from Monday." }
  ]
}
```

`message` is required even when every recipient has its own. A recipient's `message` replaces it for
that number. A number listed twice is sent once, with its last text. The whole request is one
message with one `message_id`.

The answer is `200` even when some or all recipients are refused. Always read `failure_report`:

```json
{
  "status": 200,
  "message": "success",
  "message_id": "0193b8a9-11c4-7e0b-8f26-5d9a3c7b2e41",
  "failure_report": {
    "total_sent": 1,
    "total_failed": 1,
    "failed_recipients": [
      { "country": "RW", "reason": "NOT_ENOUGH_CREDIT", "message_count": 1, "recipients": ["250722123456"] }
    ]
  }
}
```

`total_sent` counts recipients accepted for sending, not delivered. `failed_recipients` is `null`
when nobody is refused. Refused recipients are not charged. Reasons: `INVALID_PHONE_NUMBER`,
`UNSUPPORTED_COUNTRY` (country `UNKNOWN`), `NOT_ENOUGH_CREDIT`, `CONTACT_DISABLED`, `EMPTY_MESSAGE`,
`SYSTEM_ERROR` (our side; those numbers can be sent again later).

### Check message status: `POST /sms_status`

A `POST` with a body, although it only reads.

```json
{ "message_id": "0193b8a4-6f1e-7c52-9d3a-2b7e4c1f8a90", "phone": "250788123456" }
```

```json
{
  "status": 200,
  "data": {
    "status": "DELIVERED",
    "message_id": "0193b8a4-6f1e-7c52-9d3a-2b7e4c1f8a90",
    "phone": "250788123456",
    "country": "RW",
    "sender_id": "SWIFTQOM",
    "message": "Your order is ready.",
    "error_message": ""
  }
}
```

| `data.status` | Meaning | Final |
|---|---|---|
| `PENDING` | accepted and paid for, waiting to be sent | no |
| `SENDING` | being handed to the mobile network | no |
| `SENT` | the network accepted it, no delivery report yet | no |
| `DELIVERED` | the network confirmed it reached the phone | yes |
| `FAILED` | not sent; reason in `error_message` | yes |
| `REVIEW` | the network may or may not have accepted it; never resent automatically | no |
| anything else (`UNDELIV`, `EXPIRED`, `REJECTD`, ...) | final state from the network: not delivered | yes |

Poll gently: every 30 to 60 seconds, and stop at a final status. Prefer callbacks.

## Errors

API errors are JSON:

```json
{ "status": 400, "message": "Not enough credit to send message to RW", "trace_id": "" }
```

Show `message` to the developer. On a `500` the `trace_id` is filled: include it in a bug report.

| Status | Message | Meaning |
|---|---|---|
| 401 (400 on older releases) | `Please provide a valid api key` | header missing or the key is malformed |
| 401 (400 on older releases) | `Invalid API Key, not found` | unknown or deleted key |
| 401 (400 on older releases) | `API Key expired` | generate a new key |
| 400 | `Please provide all required data` | body is not JSON, or `Content-Type` is missing |
| 400 | `Data is not valid, ...` | a field is missing or malformed |
| 400 | `Sender id does not exists` | not registered for the account |
| 400 | `You are not allowed to use this sender id` | not approved yet, or rejected |
| 400 | `Unsupported country for the provided phone number, ...` | wrong country code |
| 400 | `Not enough credit to send message to RW` | top up in the app |
| 400 | `This number is a disabled contact of the account (do not message)` | never message it |
| 404 | `Message not found` | `sms_status`: wrong ID or phone |
| 429 | (may not be JSON) | more than 1,000 requests a minute; wait and continue |
| 500, 503 | `..., Sorry for the inconvenience! ... Trace_id: ...` | our side |
| 504 | (may not be JSON) | gateway timeout; for a send the outcome is unknown |

Key errors are detected by the message as well as the status, because older releases answer `400`.
Always check the `Content-Type` of the response before parsing JSON.

## 403 with an HTML page: the Cloudflare challenge

swiftqom.io is protected by Cloudflare. Sometimes Cloudflare stops a request before it reaches the
API. It looks like this:

- status `403` (sometimes `503`)
- `Content-Type: text/html`, a page titled "Just a moment..."
- response headers `server: cloudflare`, `cf-mitigated: challenge` and `cf-ray`

What it means: the request never reached SwiftQom. Nothing was sent, nothing was charged, and the
API key was not checked. It is an automatic decision about the network address and the client that
made the request. It says nothing about the account, the key or the request body.

**Do not tell the user to ask SwiftQom to whitelist an IP address or to disable the challenge.**
SwiftQom does not exempt individual addresses and does not switch the protection off. That request
goes nowhere. The fix is on the caller's side:

1. **Confirm it is the address.** Run the same request from another network, such as the
   developer's machine or another server. If it works there, the code is right and the outbound
   address of the failing server is the one being challenged.
2. **Change the outbound address of the failing server.** Attach a new static address (an Elastic
   IP or a NAT gateway on AWS, a reserved address elsewhere), or move the part that calls SwiftQom
   to another region or provider, or relay SwiftQom calls through a server of the user's whose
   address works. Shared and recycled cloud addresses are challenged more often than a dedicated
   static one.
3. **Be a plain API client.** Call from a server, not through a VPN, a proxy or Tor. Use HTTPS, a
   standard HTTP library with current TLS, a `User-Agent` that names the application, and
   `Accept: application/json`.
4. **Stop retry loops.** After a challenge wait a few minutes before the next attempt and cap the
   attempts. Hammering a challenged address keeps it flagged. (Retrying later is safe: nothing was
   sent.)
5. **Never try to pass or get around the challenge**: no headless browsers, no browser
   impersonation, no challenge-solving services. It does not work for long and gets the address
   blocked outright.
6. **Report it clearly in the code.** Raise a distinct error such as "blocked by Cloudflare before
   reaching SwiftQom" with the `cf-ray` value, so nobody debugs the API key or the payload.

Only if a clean, static address is still challenged after all of this: the user can send SwiftQom
support the `cf-ray` value, the time and the address so the event can be looked up. Support can say
what stopped it. It cannot exempt an address.

## Delivery callbacks

If the API key was created with a callback URL (https, public), SwiftQom posts each status change
of messages sent with that key: `SENT`, `DELIVERED`, `FAILED`, and the network's final states. A
delivered message produces two callbacks. Recipients refused in the send response produce none.

Headers: `X-SwiftQom-Event: message.status`, `X-SwiftQom-Delivery: <delivery id>`,
`X-SwiftQom-Timestamp: <unix seconds>`, `X-SwiftQom-Signature: v1=<hex>`,
`User-Agent: SwiftQom-Callbacks/1`.

```json
{
  "event": "message.status",
  "delivery_id": "0193b8a5-02d7-7a41-b6e3-91c4f7d8a215",
  "message_id": "0193b8a4-6f1e-7c52-9d3a-2b7e4c1f8a90",
  "phone": "250788123456",
  "status": "DELIVERED",
  "error_message": "",
  "sender_id": "SWIFTQOM",
  "country": "RW",
  "sms_count": 1,
  "sent_at": "2026-12-12T09:14:03.527310+00:00",
  "delivered_at": "2026-12-12T09:14:09.118204+00:00",
  "occurred_at": "2026-12-12T09:14:09.201877+00:00"
}
```

The handler must:

- verify the signature on the raw body, before JSON parsing
- answer any `2xx` within 10 seconds, then do slow work
- skip a `delivery_id` it has already handled (events can repeat)
- not let a late `SENT` overwrite a `DELIVERED` (events can arrive out of order)

Failed deliveries are retried after 30 s, 2 min, 10 min, 30 min, 1 h, 3 h and 6 h (eight attempts),
and dropped after 24 hours.

Signature: `signing_secret = hex(HMAC-SHA256(key = API key, message = "swiftqom-callback-signing-v1"))`,
then `signature = "v1=" + hex(HMAC-SHA256(key = signing_secret, message = timestamp + "." + raw_body))`.
Compare with `X-SwiftQom-Signature` in constant time.

```js
import crypto from "node:crypto";

const signingSecret = crypto
  .createHmac("sha256", process.env.SWIFTQOM_API_KEY)
  .update("swiftqom-callback-signing-v1")
  .digest("hex");

export function isFromSwiftQom(rawBody, headers) {
  const timestamp = headers["x-swiftqom-timestamp"] ?? "";
  const received = Buffer.from(headers["x-swiftqom-signature"] ?? "");
  const expected = Buffer.from(
    "v1=" + crypto.createHmac("sha256", signingSecret).update(timestamp + ".").update(rawBody).digest("hex"),
  );
  return received.length === expected.length && crypto.timingSafeEqual(received, expected);
}
```

```python
import hashlib, hmac, os

signing_secret = hmac.new(
    os.environ["SWIFTQOM_API_KEY"].encode(), b"swiftqom-callback-signing-v1", hashlib.sha256
).hexdigest()

def is_from_swiftqom(raw_body: bytes, headers) -> bool:
    timestamp = headers.get("X-SwiftQom-Timestamp", "")
    expected = "v1=" + hmac.new(
        signing_secret.encode(), timestamp.encode() + b"." + raw_body, hashlib.sha256
    ).hexdigest()
    return hmac.compare_digest(expected, headers.get("X-SwiftQom-Signature", ""))
```

## Reference client

Adapt this to the project's language and HTTP library. Keep its behaviour: the headers, the
timeouts, the `204` case, the content-type check, the distinct Cloudflare error, and no automatic
retry of sends.

```js
// Node.js 18+
const BASE = "https://swiftqom.io/api/dev/api/v1";
const USER_AGENT = "YourApp/1.0 (+https://yourapp.example)"; // name the real application

export class SwiftQomError extends Error {
  constructor(message, details) {
    super(message);
    Object.assign(this, details); // status, kind, traceId, rayId
  }
}

async function call(method, path, body, timeoutMs = 15_000) {
  const response = await fetch(BASE + path, {
    method,
    headers: {
      "x-api-key": process.env.SWIFTQOM_API_KEY,
      "Accept": "application/json",
      "User-Agent": USER_AGENT,
      ...(body ? { "Content-Type": "application/json" } : {}),
    },
    body: body ? JSON.stringify(body) : undefined,
    signal: AbortSignal.timeout(timeoutMs),
  });

  if (response.status === 204) return null;

  const text = await response.text();
  const isJson = (response.headers.get("content-type") ?? "").includes("application/json");

  if (!isJson) {
    const challenged =
      response.headers.get("cf-mitigated") === "challenge" || /just a moment/i.test(text);
    throw new SwiftQomError(
      challenged
        ? "Blocked by Cloudflare before reaching SwiftQom. Nothing was sent. Change the outbound IP of this server; SwiftQom does not whitelist addresses."
        : `Unexpected ${response.status} response from the gateway`,
      {
        status: response.status,
        kind: challenged ? "cloudflare_challenge" : "gateway",
        rayId: response.headers.get("cf-ray"),
      },
    );
  }

  const data = JSON.parse(text);
  if (!response.ok) {
    throw new SwiftQomError(data.message, { status: response.status, kind: "api", traceId: data.trace_id });
  }
  return data;
}

export const listSenderIds = () => call("GET", "/sender_id");
export const getBalance = (country = "RW") => call("GET", `/balance/send-sms/${country}`);
export const sendSms = (phone, senderId, message) =>
  call("POST", "/send_sms", { phone, sender_id: senderId, message }, 60_000);
export const sendBulkSms = (senderId, message, recipients) =>
  call("POST", "/send_bulk_sms", { sender_id: senderId, message, recipients }, 75_000);
export const getStatus = (messageId, phone) =>
  call("POST", "/sms_status", { message_id: messageId, phone });
```

## Before you finish

- The key is read from the environment and appears in no file, log or error message.
- Phone numbers are converted to 12 digits before every send.
- `GET /sender_id` was used to prove the key and the network path.
- Sends are not retried automatically, and bulk sends read `failure_report`.
- A non-JSON response is reported as a gateway or Cloudflare problem, not parsed.
- The `message_id` of every send is stored so its status can be followed.

Full reference for people: https://swiftqom.io/docs
