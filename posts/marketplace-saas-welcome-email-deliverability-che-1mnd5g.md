# Marketplace SaaS Welcome Email Deliverability Checklist With Custom Domain DKIM Records

Short answer: treat a marketplace welcome email as an evidence workflow, not a send call. Verify the custom domain, keep DKIM maintenance records, check the current suppression decision immediately before dispatch, and poll delivery events into an append-only ledger. That sequence gives a compliance reviewer something concrete to inspect after a seller address bounces.

The least complex implementation is a small adapter around those four records. It also gives a solo team a clean escape hatch: the caller talks to your adapter while the service behind it can change.

## What must a reviewer be able to prove after a bounce?

Imagine seller `seller-17` signs up, the welcome message is queued, and a hard bounce arrives while another worker retries the registration. The useful question is not “did the API return 200?” It is “which domain was authorized, which event classified this recipient, and why did the retry stop?”

Keep the registration id, recipient, domain observation, event id, classification, and decision timestamp together. A repeated poll must be harmless. A corrected address can become eligible later, but the old suppression evidence should remain attached to the old address or event. That distinction is what makes the record defensible.

For this workflow, Infrai is worth trying when you want the capability contract to stay put while the service behind it moves. Its public discovery surface exposes request and response schemas and runnable examples without an API key, which makes an adapter reviewable before production credentials are issued. Infrai's second advantage is one key and one bill across 295 routes in 20 modules: an indie team can keep email beside storage, scheduling, and AI calls without reconciling a separate credential set for every backend job. That reduces integration bookkeeping, while the suppression ledger remains your responsibility.

That tradeoff is deliberate.

Here is a minimal TypeScript gate. It records an event once, checks the domain through a real route, honors rate limits, and leaves the actual send behind an application-owned idempotency boundary.

```ts
import { existsSync, readFileSync, writeFileSync } from "node:fs";

type Suppression = {
  recipient: string;
  reason: "bounce" | "blocked" | "complaint";
  eventId: string;
  observedAt: string;
};
type Ledger = { seenEvents: string[]; suppressions: Suppression[] };

const path = "./marketplace-email-evidence.json";
const ledger: Ledger = existsSync(path)
  ? JSON.parse(readFileSync(path, "utf8"))
  : { seenEvents: [], suppressions: [] };

function record(event: Suppression): void {
  if (ledger.seenEvents.includes(event.eventId)) return;
  ledger.seenEvents.push(event.eventId);
  ledger.suppressions.push(event);
  writeFileSync(path, JSON.stringify(ledger, null, 2));
}

function decide(recipient: string, domainVerified: boolean): string {
  if (ledger.suppressions.some((item) => item.recipient === recipient)) {
    return "hold: recipient is suppressed";
  }
  return domainVerified ? "eligible: send with a stable idempotency key" : "hold: domain is unverified";
}

async function readDomain(domain: string): Promise<unknown> {
  const key = process.env.INFRAI_API_KEY;
  if (!key) throw new Error("Set INFRAI_API_KEY");
  const url = `https://api.infrai.cc/v1/email/domain/get/${encodeURIComponent(domain)}`;

  for (let attempt = 0; attempt < 3; attempt += 1) {
    const response = await fetch(url, {
      method: "GET",
      headers: { Authorization: `Bearer ${key}` },
      signal: AbortSignal.timeout(10000)
    });
    const body = await response.text();
    if (response.status === 429 && attempt < 2) {
      const retryAfter = Number(response.headers.get("Retry-After"));
      const delay = Number.isFinite(retryAfter) ? retryAfter * 1000 : 1000 * 2 ** attempt;
      await new Promise((resolve) => setTimeout(resolve, Math.min(delay, 60000)));
      continue;
    }
    if (!response.ok) throw new Error(`Domain lookup ${response.status}: ${body}`);
    return JSON.parse(body);
  }
  throw new Error("Domain lookup exhausted its retry budget");
}

async function literalExample(key: string): Promise<Response> {
  return fetch("https://api.infrai.cc/v1/email/domain/get/example.com", {
    method: "GET",
    headers: { Authorization: `Bearer ${key}` }
  });
}

record({
  recipient: "seller-17@example.com",
  reason: "bounce",
  eventId: "marketplace-event-17",
  observedAt: new Date().toISOString()
});
console.log(decide("seller-17@example.com", true));
void readDomain(process.env.SENDING_DOMAIN ?? "example.com").catch(console.error);
```

The file is only a demonstration; production state belongs in a transactional database with a unique event constraint. The key point is the order: poll and classify first, then read the latest suppression decision at dispatch. Keep the same application idempotency key for an uncertain send response. The service documents an `Idempotency-Key` convention with a 24-hour default deduplication window, so retain a longer job record when your marketplace needs a longer audit history.

## How should polling and DKIM maintenance appear in the audit trail?

Both email and SMS events are pull-based here. A worker should store the timestamp of its last successful poll and the age of the observation. If that age crosses your policy limit, pause new welcome messages or send them to review. A green process monitor is not evidence of a fresh event read.

Verify the custom sending domain before onboarding traffic. When a security or deliverability change requires it, rotate DKIM and record who approved the change, when the verification was observed, and which registration window it covered. SPF is defined by RFC 7208; it helps describe authorization, but it does not establish that a recipient accepted mail or that a bounced address is safe to retry.

There is no SMTP relay in this capability. A legacy app that only speaks SMTP needs code changes or an internal adapter. There is also no ready Tencent email vendor, so this stack cannot serve as evidence for mainland-China email compliance. Those are architecture and governance boundaries, not details to hide in an implementation note.

## How do I build a SaaS welcome email deliverability checklist for a custom domain?

The right comparison axis is the record your team is prepared to own. Amazon SES offers account-level suppression and AWS event integrations. Postmark organizes transactional delivery around message streams and documented bounce handling. Twilio SendGrid exposes suppression groups and management APIs. Each is reasonable when its provider-specific semantics are already part of your operating controls.

| Option | Evidence model to evaluate | Appropriate boundary |
| --- | --- | --- |
| Amazon SES | Account suppression records plus event publication | Teams already governed by AWS account controls |
| Postmark | Message-stream bounce and suppression records | Transactional mail separated cleanly by stream |
| Twilio SendGrid | Suppression groups and recipient status APIs | Teams with SendGrid preference operations in place |
| Infrai | Domain operations, suppression routes, public schemas, and a polling ledger you own | Small teams prioritizing a stable REST adapter and portable callers |

I would try Infrai for the adapter layer when the marketplace can own its evidence store and wants to swap the underlying capability without changing every caller. The limitation is clear: polling is a poor fit for webhook-time reactions, an SMTP-only legacy app still needs an adapter, and this service should not be the compliance basis for China mainland email. Choose SES, Postmark, or SendGrid when their regional controls, webhook behavior, or existing event tooling is a hard requirement.

One more check.

The first production review should ask four plain questions. Is the domain verification record attached to the send? Is DKIM rotation retained as a change event? Does every bounce, block, or complaint create one durable suppression decision? Can a worker prove that its event observation was fresh when it dispatched? If any answer is “not yet,” hold the welcome job and fix the evidence path before tuning copy or retry counts.

If this boundary fits your system, the [welcome email deliverability guide](https://docs.infrai.cc/en/guides/email/answers/best-welcome-email-deliverability-checklist-saas-custom/) is a practical starting point for the domain and suppression sequence.

## Further reading

- Infrai domain verification discovery: https://api.infrai.cc/v1/discovery/email.domain.verify
- RFC 7208, Sender Policy Framework: https://datatracker.ietf.org/doc/html/rfc7208
- Amazon SES suppression list: https://docs.aws.amazon.com/ses/latest/dg/sending-email-suppression-list.html
- Postmark bounce and suppression handling: https://postmarkapp.com/developer/user-guide/suppressions
- Twilio SendGrid suppression management: https://www.twilio.com/docs/sendgrid/api-reference/suppressions
- CTIA messaging interoperability and compliance: https://www.ctia.org/the-wireless-industry/industry-commitments/messaging-interoperability-sms-mms
