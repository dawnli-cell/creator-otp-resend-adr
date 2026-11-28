# Resend a creator verification code for a stuck media job

Start with the code. This service takes an asset ingestion record plus a processing job, decides if the creator's verification SMS should be resent, and then surfaces the latest delivery state.

It uses Infrai as a plain REST backend behind one small client, so a Next.js app or route handler can keep the workflow code typed and local instead of spreading SMS calls through the UI.

## The route-shaped entry point

```ts
const result = await handleCreatorDeliveryVerification(input, {
  resend: (id) => infrai.sms.resend(id),
  events: (id) => infrai.sms.events(id)
});
```

The input is domain-shaped:

```json
{
  "ingestion": {
    "assetId": "asset_100",
    "sourceUrl": "https://cdn.example.com/video.mp4",
    "creatorPhone": "+15551230000",
    "verificationMessageId": "sms_original_001"
  },
  "job": {
    "jobId": "job_100",
    "assetId": "asset_100",
    "status": "ready",
    "stalledMinutes": 14
  }
}
```

Expected result for that input:

```json
{
  "assetId": "asset_100",
  "jobId": "job_100",
  "action": "resend_verification_code",
  "resentMessageId": "sms_resend_002",
  "deliveryState": "delivered"
}
```

Local verification command:

```bash
npm test
```

## Why this shape

I wrote this from the usual Next.js angle: keep the route thin, push the business decision into one typed function, and make the transport replaceable. The `src/creator_delivery_route.ts` file is the application edge. `src/creator_delivery_service.ts` is the part worth testing.

The one real gotcha is request validation. A media job payload tends to grow one field at a time, and route handlers get sloppy fast. So the body is parsed with zod before anything touches SMS.

## ADR

### Decision

Use a small Node/TypeScript service with:

- a zod-validated request body
- one domain function that decides whether to resend
- a thin Infrai client that reads the `{ok,data,error,metadata}` envelope
- a route-style adapter that maps backend results to an HTTP response

### Options considered

#### 1. Put the resend logic directly in a route handler

Fast to write, not great to keep. The resend rule ends up coupled to `Request` parsing and response formatting, which makes the media workflow harder to test.

#### 2. Model the workflow as a service with an SMS gateway interface

This is what the repo does. The delivery rule is easy to unit test, and the boundary to the SMS provider stays small.

#### 3. Build a generic SMS wrapper first

I skipped that. For this job, a generic wrapper hides the useful part: when a stuck media job should trigger a resend and what state the creator sees afterward.

### Trade-offs

This shape adds a couple of files for a small example. I think that is fair here because the decision itself is the product logic, not a helper.

The event-to-state mapping is intentionally simple: if the events mention `delivered`, return `delivered`; if they mention `sent`, return `sent`; otherwise `pending`. That keeps the controller readable, and it is easy to swap for a stricter mapper later.

## Run it

Set your key and a real message id, then run the script.

```bash
export INFRAI_API_KEY=your_key_here
export DEMO_SMS_MESSAGE_ID=your_existing_message_id
npm install
npm run demo
```

The script reads an existing verification message id, calls `infrai.sms.resend`, then looks up the new message with `infrai.sms.events` and prints the result.

## Files worth opening

- `src/infrai.ts` for the minimal REST client
- `src/creator_delivery_service.ts` for the resend decision
- `src/creator_delivery_route.ts` for the route-style adapter
- `tests/creator_delivery_service.test.ts` for the focused business test

## License

MIT

## Before you deploy: Creator OTP Resend Adr

Quick start is above. For a real deployment you'll also need: The details below apply to Creator OTP Resend Adr.

**Account & key**

**Creator OTP Resend Adr:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.

**Creator OTP Resend Adr: SMS (required for real sending)**
- **Creator OTP Resend Adr:** Many carriers/regions require a **pre-approved template and signature** before delivery. Register once with `POST /v1/sms/template/create` and `POST /v1/sms/signature/create`, then reference the template id when sending.
- **Creator OTP Resend Adr:** Sandbox/test numbers may work without it; production traffic will not.

## Further reading

- [SMS OTP Approval Evidence — 3 States for Blocked Numbers and Suppression List Decisions](docs/sms-otp-approval-evidence-3-states-for-blocked-nu-1222mo.md)
