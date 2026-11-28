# SMS OTP Approval Evidence — 3 States for Blocked Numbers and Suppression List Decisions

Integrating a suppression lookup into an approval reminder is straightforward; deciding what the resulting audit record proves requires more care. Short answer: for a B2B SaaS compliance notice, keep dispatch eligibility, authentication, and approval as three separate ledger states, check blocked numbers before releasing an SMS OTP, and record a suppressed attempt without treating it as delivery. This adds explicit state handling to the integration, but prevents a transport response from becoming evidence that a customer authenticated or approved a notice.

For a Node.js SMS OTP 2FA implementation, the useful example is therefore a transactional auth flow with a suppression decision inside it, rather than a standalone send call. The Go example below expresses that decision as a small policy function; the application hosting it still needs durable storage, a dispatcher, and a verification service. The design goal is an auditable delivery record whose claims remain limited to the evidence actually received.

## How should an SMS OTP 2FA flow audit suppression list decisions for approval reminders?

Very little about receipt. In the proposed model, a blocked number means that the current policy forbids this dispatch to this destination. It says nothing about whether the recipient saw an earlier notice, controls another communication channel, or has authority to approve the underlying request. A suppression decision should therefore produce an explicit event, with its reason and policy revision, while leaving authentication and approval untouched.

Keep those claims separate.

Consider an illustrative approval request named `notice-42`, belonging to tenant `tenant-c`, with an immutable notice revision and a designated approver. The reminder points the approver toward an authenticated application session. An OTP challenge belongs to that authentication context; the approval event belongs to the notice revision. Those relationships are proposed application invariants, not properties supplied by an SMS response, and they should be visible in the data model before a transport adapter is connected.

OWASP's Forgot Password Cheat Sheet describes security requirements for recovery tokens and codes, including secure generation, sufficient length, secure storage, expiration, and single use. It also calls for protections against excessive automated requests. That guidance informs the challenge lifecycle here, but it is recovery guidance: it does not establish that a particular SMS-based approval design satisfies a regulatory requirement or a chosen assurance level. Whether SMS is acceptable for this notice requires the organization's actual security and compliance requirements.

An audit trail preserves evidence. It cannot supply a missing legal standard for delivery, identity, consent, or approval.

## Derive the record from the claims it must support

Use three independent state dimensions. Dispatch records whether a message is pending, suppressed, submitted, or associated with a reported delivery outcome. Authentication records whether the relevant challenge remains pending, has expired, or was successfully consumed. Approval records whether an authorized actor accepted the specified notice revision. These labels are an example schema; the important constraint is that changing one dimension must not silently advance another.

Suppose a dispatch attempt is suppressed and the recipient later signs in through an approved existing route. Authentication can then succeed, and an authorized approval may follow, without rewriting that earlier suppressed attempt into a delivered message. Conversely, a delivery report should leave the challenge unverified. Delivery and authentication answer different questions, and reconciliation should preserve the difference even when the events arrive close together.

For each attempted dispatch, retain a tenant-scoped intent identifier, notice revision, recipient reference, purpose, policy revision, decision reason, and event timestamp. Use a reference to protected contact data rather than copying the raw phone number throughout the audit log. Record transport identifiers and reported outcomes in subsequent events, with their provenance, so an investigator can distinguish an internal policy decision from an external delivery assertion. The retention period and permitted access to this evidence must come from the applicable compliance policy; this note specifies no universal retention interval.

A retry is the same intent.

That requires a deliberate idempotency boundary. In this design, a retry of one reminder reuses its intent identifier, while a newly authorized reminder gets another identifier; neither changing a queue attempt number nor receiving a duplicate callback creates another business intent. Persist the intent and its dispatch work atomically, enforce uniqueness on the tenant and intent pair, and make callback processing idempotent against a stable event identity when one is available. These are implementation requirements to verify, rather than guarantees implied by the word transactional.

The exactly-once mindset belongs at the business-effect boundary: one consumed challenge cannot authorize repeated approvals, and one approval intent cannot create repeated ledger transitions. It does not justify claiming exactly-once SMS delivery. An ambiguous transport outcome needs reconciliation before an operator or worker authorizes another send.

## Put the suppression decision inside the dispatch contract

A useful integration contract returns a decision that can be stored, instead of letting every caller interpret a Boolean block flag differently. The following Go function is deliberately limited to that contract. Its input is a validated snapshot assembled by the caller; it neither generates an OTP nor sends a message. A missing suppression result produces a deferred decision, which prevents a lookup failure from being mistaken for permission.

```go
package notice

import "errors"

type Snapshot struct {
    TenantID         string
    IntentID         string
    NoticeRevision   string
    PolicyRevision   string
    ChallengeActive  bool
    SuppressionKnown bool
    Blocked          bool
}

type Decision struct {
    State  string
    Reason string
}

func Decide(s Snapshot) (Decision, error) {
    if s.TenantID == "" || s.IntentID == "" ||
        s.NoticeRevision == "" || s.PolicyRevision == "" {
        return Decision{}, errors.New("missing decision context")
    }
    if !s.ChallengeActive {
        return Decision{State: "closed", Reason: "challenge_inactive"}, nil
    }
    if !s.SuppressionKnown {
        return Decision{State: "deferred", Reason: "suppression_unknown"}, nil
    }
    if s.Blocked {
        return Decision{State: "suppressed", Reason: "destination_blocked"}, nil
    }
    return Decision{State: "eligible", Reason: "policy_allows"}, nil
}
```

Eligibility is a snapshot.

The dispatcher must re-evaluate eligibility when releasing work, because a suppression change after enqueueing can invalidate an earlier decision. Define how policy changes serialize with release, and record the policy revision used at that boundary; a preliminary check followed by an unrelated send cannot establish that ordering. Even a correctly ordered release cannot recall a message already handed off, so the audit record must identify where the application's control ends.

Challenge consumption needs its own atomic condition: a challenge that is expired or already used cannot become valid because the delivery record says submitted. Bind verification to the intended authentication context, apply attempt limits, and keep the secret code out of audit events. The approval operation then checks the authenticated actor's authority and the notice revision independently. This extra work is the integration cost of preserving meaningful evidence.

## Compare integration effort after defining the evidence

Once these semantics are explicit, integration choices become easier to compare without ranking messaging products. The relevant question is how much application state and reconciliation each approach leaves the team to implement. A short adapter can still require a substantial operational contract.

| Approach | Immediate integration work | Evidence work still required |
| --- | --- | --- |
| Send from the request handler | Connect a transport call to the request | Persist intent, resolve ambiguous outcomes, and reconcile retries |
| Dispatch from durable queued work | Add durable intent creation and worker processing | Enforce uniqueness, order suppression decisions, and reconcile outcomes |
| Coordinate an approved alternate channel | Define channel selection and recipient eligibility | Preserve channel-specific evidence and an independent authentication decision |

For this compliance-notice scenario, choose according to the evidence the application must retain and the team's ability to operate it. A durable worker is a reasonable design proposal where the business transaction must survive a process interruption, but it introduces queue operation, replay controls, and reconciliation ownership. It also does not remove the need to examine the transport's documented retry and outcome semantics before implementation.

The trade-off is additional persistence and operational ownership. This approach is not suitable for a team that cannot maintain reconciliation or define an authorized recovery procedure; its limitation is that an application ledger cannot independently prove human receipt. It does not support treating a delivery report as approval. Where the governing policy requires stronger receipt evidence, use a separately approved acknowledgment process and preserve its evidence alongside the dispatch record.

Email fallback deserves a separate policy decision. Yahoo's sender guidance covers authentication, sender practices, and unsubscribe requirements for relevant traffic; it does not establish that an email reached a particular human or that the recipient approved a notice. A blocked SMS destination must not automatically trigger email unless the application's approved contact and channel policies permit that action. Compare operational effort, including incident investigation and retention administration, before comparing message charges.

## Roll out with reconciliation as the acceptance test

Begin with recorded decisions for a controlled set of test intents, then enable dispatch for a limited tenant cohort whose contact policy and approval requirements are understood. Exercise a blocked destination, an unavailable suppression result, an expired challenge, repeated processing of one intent, and a policy change between enqueue and release. These are proposed acceptance cases, not reported production results.

Test the ambiguous boundary too: simulate a transport accepting work while the worker loses the response, then verify that reconciliation preserves uncertainty instead of blindly creating another send. Replay delivery events and attempt to consume the same challenge twice. Assert the resulting business records, including unchanged approval state where no approval occurred.

Track deferred decisions, suppressed attempts, unresolved transport outcomes, and reconciliation age separately, with access controls on recipient evidence. Before expanding the rollout, require a reviewer to reconstruct one notice from intent through its reported delivery outcome, authentication, and approval. If the record cannot distinguish those claims, the integration is unfinished, regardless of how few lines the send call required.

## Sources

### References

- OWASP Forgot Password Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html
- Yahoo Sender Best Practices and Requirements: https://senders.yahooinc.com/best-practices/
