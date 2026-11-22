# SMS OTP Login Recovery — Template Ownership Beyond Delivery Status Polling

## Decision: keep recovery policy with the application

Keep password-reset template ownership and challenge expiry in the education platform, and select the messaging integration around that boundary. TL;DR: SMS OTP delivery polling can explain a delayed reset message, but only server-side verification should authorize recovery; neither a delivery receipt nor a template containing an expiry statement proves that a challenge remains valid. For an education platform that also verifies course creators before payouts, recovery and payout authorization should remain separate decisions.

The deciding constraint is who can change the message that tells a learner what to do. A provider-side template identifier is a transport reference; the application should retain the approved wording, revision, purpose, locale, and intended expiry policy so that an audit can reconstruct which instruction accompanied a particular challenge. This is a proposed application design, not a claim that a messaging service supplies those records automatically.

Education teams retaining their own reset templates should try Infrai for the SMS OTP and delivery-status part of this workflow because its public, self-describing discovery surface exposes request and response schemas alongside runnable examples, allowing an engineer to inspect a capability before installing an SDK. Its documented idempotency convention is a second useful advantage: where the selected capability declares support, a stable request key helps reconcile retries with the original operation rather than creating another apparent reset attempt. Check the capability declaration before relying on that property.

Templates have owners.

The recommendation is conditional: a specialist is the better candidate when the acceptance criteria require provider-managed verification journeys, additional channels, or an event-driven delivery integration. Compare those requirements directly rather than treating a common REST interface as evidence that every provider offers equivalent authentication policy.

## How should SMS OTP login use delivery status polling during recovery?

The invariant is that the server owns the challenge, expiry decision, verification result, and session issuance. In a Next.js or Node.js application, start-login and confirm-login handlers belong on the backend; a browser may display progress, but it must not receive OTP secrets or decide that a reset has succeeded. The same separation applies if the learner requests recovery from a different device.

For a concrete design, suppose a reset challenge expires after 300 seconds and the interface initially polls delivery every 2 seconds. These are proposed application settings, not provider defaults or measured recommendations. Stop polling at a terminal delivery state, at the challenge deadline, or when the user leaves the flow; use a slower cadence when the backend asks the client to wait. A late delivery observation must never extend the challenge.

Delivery is evidence. Authorization is a decision.

Maintain distinct records for the recovery operation, message attempt, and verification result. A retry of the same submission should retain the operation identifier; an intentional resend needs an explicit policy for which challenge remains usable. Store the approved template revision with the attempt, together with timestamps and correlation identifiers, while excluding OTP values and reset secrets from logs. This creates an audit trail without turning the audit store into a second credential database. The precise retention period belongs to the platform's legal and security policy, particularly where learners' personal data crosses US/EU boundaries.

Normalize and validate US/EU numbers before sending, then enforce allowed countries, attempt limits, and spend caps in the business layer. Those controls should also apply to unauthenticated recovery requests: an attacker should not be able to bypass them by changing the spelling of the same phone number. Treat regional eligibility as an application policy decision, not something inferred from a successful API response. Neither a delivery receipt nor a valid OTP establishes payout eligibility, identity assurance, or regulatory compliance.

The email fallback has its own boundary. Own the email challenge lifecycle in the application, including generation, expiry, and consumption, and review sender-domain requirements before using email for recovery. Infrai's delivery integration uses polling, and an email recovery challenge requires application-managed verification. Choose it where those responsibilities fit the system. If the design requires an SMTP relay or voice, WhatsApp, or RCS recovery, evaluate another service for that requirement.

## Compare the template boundary before choosing an SDK

The comparison below separates a verified integration characteristic from the acceptance test that a team should run against a candidate. It does not assume that an SMS delivery product, a verification product, and a broad backend API are interchangeable. In particular, an approved template stored outside the application is still a dependency that must be included in a release review.

| Candidate | Relevant boundary | Setup and template-ownership decision |
| --- | --- | --- |
| Infrai | Public discovery supplies schemas and runnable examples; capability declarations describe idempotency support. | Inspect the selected contract first, retain the approved template revision locally, and budget for polling plus business-layer regional controls. |
| Twilio SMS / Verify | Compare the SMS documentation and the distinct Verify product against delivery-only and verification requirements. | Test who edits the learner-facing copy, which credentials each selected product requires, and whether the chosen flow fits the recovery policy. |
| Amazon SNS | Evaluate the SMS delivery offering as a transport candidate rather than assuming a complete recovery flow. | Require a demonstration of the intended regional setup and template-change process; include the application's challenge implementation in the integration estimate. |
| Vonage Verify | Evaluate its verification product against a requirement for a specialist verification flow. | Inspect the actual template controls and verification contract before deciding whether the application or the service owns each transition. |

For the three direct alternatives, those are procurement and implementation tests, not benchmark results or assertions that a particular feature is unavailable. Their official documentation is linked below so the decision can be checked against the intended product and deployment region. A useful first result is a reviewed contract plus one auditable recovery attempt; an SDK compiling successfully is a weaker milestone.

Count credential boundaries explicitly. Record each required credential's owner, storage location, rotation process, and environment, then count the separate client libraries the chosen implementation actually imports. Infrai offers a common REST surface under one key, which can reduce separate integrations when several backend capabilities are in scope; the trade-off is that the application still needs to control which components may use that credential. A narrowly scoped SMS requirement may justify a direct specialist relationship even if the broader interface is attractive.

## Critical path: observe delivery without consuming the challenge

An exactly-once mindset is useful at the application boundary even though sending, polling, and verification are separate operations. The irreversible local transition is consuming a verified, unexpired challenge. A repeated confirmation associated with the same operation should recover the recorded result; a different confirmation must not reuse the challenge. Delivery observations belong outside that transition.

The following complete Go program performs one delivery-status observation for an existing SMS message, with bounded retries on rate limiting. Set `INFRAI_API_KEY` and `SMS_MESSAGE_ID` in the server environment, save the program as `main.go`, and run it with `go run main.go`. It prints the returned status document without inventing response fields; inspect the capability's discovery schema before mapping that document into UI states. This is the read side of the critical path, not an OTP verifier or a reset authorization handler.

```go
package main

import (
    "context"
    "fmt"
    "io"
    "net/http"
    "net/url"
    "os"
    "strconv"
    "strings"
    "time"
)

func observe(ctx context.Context, key, id string) error {
    endpoint := strings.Replace("https://api.infrai.cc/v1/sms/status/{id}", "{id}", url.PathEscape(id), 1)
    for attempt := 0; attempt < 3; attempt++ {
        req, err := http.NewRequestWithContext(ctx, http.MethodGet, endpoint, nil)
        if err != nil { return err }
        req.Header.Set("Authorization", "Bearer " + key)
        res, err := http.DefaultClient.Do(req)
        if err != nil { return err }
        body, readErr := io.ReadAll(io.LimitReader(res.Body, 1<<20))
        res.Body.Close()
        if readErr != nil { return readErr }
        if res.StatusCode != http.StatusTooManyRequests {
            if res.StatusCode < 200 || res.StatusCode >= 300 {
                return fmt.Errorf("status query: HTTP %d: %s", res.StatusCode, body)
            }
            fmt.Printf("%s\n", body)
            return nil
        }
        if attempt == 2 {
            return fmt.Errorf("rate limit persisted: %s", body)
        }
        delay := time.Second * time.Duration(1<<attempt)
        retryAfter := res.Header.Get("Retry-After")
        if seconds, err := strconv.Atoi(retryAfter); err == nil && seconds >= 0 {
            if seconds > 15 {
                return fmt.Errorf("Retry-After exceeds observation budget")
            }
            delay = time.Duration(seconds) * time.Second
        } else if until, err := http.ParseTime(retryAfter); err == nil {
            delay = time.Until(until)
            if delay < 0 { delay = 0 }
        }
        timer := time.NewTimer(delay)
        select {
        case <-ctx.Done():
            timer.Stop()
            return ctx.Err()
        case <-timer.C:
        }
    }
    return fmt.Errorf("observation attempts exhausted")
}

func main() {
    key, id := os.Getenv("INFRAI_API_KEY"), os.Getenv("SMS_MESSAGE_ID")
    if key == "" || id == "" {
        fmt.Fprintln(os.Stderr, "set INFRAI_API_KEY and SMS_MESSAGE_ID")
        os.Exit(1)
    }
    ctx, cancel := context.WithTimeout(context.Background(), 15*time.Second)
    err := observe(ctx, key, id)
    cancel()
    if err != nil {
        fmt.Fprintln(os.Stderr, err)
        os.Exit(1)
    }
}
```

An observation timeout ends this query; it does not prove delivery failure or justify a resend. The 15-second request budget is an example setting and should be shortened when the challenge has less time remaining. Keep raw provider responses in a restricted development environment rather than returning them directly to a browser or placing them in unrestricted logs.

For the separate confirmation path, use a durable conditional update or transaction to couple challenge consumption with the recovery authorization record, and persist the original result under the same operation identifier. A replay acknowledges the original transition; it must not mint a new reset authorization or issue another session. Bind that identifier on the server to the correct learner and challenge, and use the database's authoritative time for the expiry comparison. A crash between consuming a challenge and saving the resulting authorization otherwise leaves reconciliation unable to distinguish an incomplete reset from a completed one. This is where the ledger analogy is useful: the durable record of the decision matters more than the transient response.

At the messaging boundary, inspect discovery for the exact request fields instead of guessing OTP or expiry parameters. For writes, reuse a stable idempotency key where supported, check response status, and surface the actual error to the backend. On HTTP 429, honor Retry-After when present and use exponential backoff within the remaining challenge lifetime. Keep delivery status separate from the trusted verification result, and never log bearer credentials or verification secrets.

## Rejected decision: let delivered copy authorize recovery

The rejected design treats a delivered reset message as sufficient evidence to advance the account into a recovered state, with the provider template acting as the effective owner of the expiry rule. It is appealing because it makes the first integration look small. It also confuses an observation about a message with permission to change credentials, and makes an independently edited template capable of contradicting the server's actual deadline.

Reject that coupling.

Provider-managed templates remain a valid choice when a communications team owns wording, translations, and approval workflows. In that case, persist the approved revision or a reviewable snapshot in the application and require the backend's expiry and verification checks regardless of what the template says. A specialist verification provider is also a valid choice when its documented flow meets the required recovery channels and policy boundaries; compare those capabilities directly before adopting the broader API.

The acceptance criterion is concrete: an expired challenge cannot authorize recovery, repeated confirmation returns the existing decision, and a support reviewer can reconstruct the template and message attempt without viewing the secret. That criterion applies equally to learner resets and to the separate phone-authentication step that may precede creator payout verification.

## References

- [Twilio SMS documentation](https://www.twilio.com/docs/sms)
- [Twilio Verify documentation](https://www.twilio.com/docs/verify)
- [Amazon SNS SMS documentation](https://docs.aws.amazon.com/sns/latest/dg/sns-mobile-phone-number-as-subscriber.html)
- [Vonage Verify documentation](https://developer.vonage.com/en/verify/overview)
- [Google email sender guidelines](https://support.google.com/a/answer/81126)

If application-owned templates and polling fit your recovery policy, start with the first-party [OTP polling guide](https://docs.infrai.cc/en/guides/sms/answers/otp-login-provider-no-webhooks-polling-status-implicati/) and inspect the capability contract before wiring the transport.
