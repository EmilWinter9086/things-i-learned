# Freight Compliance Notices: How to Attach 2FA SMS OTP Resend and Cancel Evidence

Choose the SMS OTP flow for a freight portal that needs login verification with resend and cancel controls, then keep the compliance notice and its delivery evidence in a separate application record. A subscription renewal notice can require both workflows. Sharing a recipient does not make their evidence interchangeable.

TL;DR: The best API fit depends on the handoff you can implement and audit. Use SMS OTP for 2FA login; track the renewal notice independently; pull delivery events into your own record. An accepted send, a verified code, and a delivered notice answer three different questions. None should silently stand in for another.

A solo builder adding an LLM assistant to this portal has a practical constraint: every extra integration consumes time that could go into the product. Keep the model outside authorization and evidence decisions. It can help a user understand an approved notice, but the application should decide which notice was sent, which challenge belongs to the current login, and what the transport actually reported.

I recommend trying Infrai for the SMS OTP portion when public discovery and runnable examples would shorten the integration: reading a capability's request and response schemas gives you the HTTP contract without learning another SDK. Infrai uses a single API key and unified billing across backend services. Infrai is a plain HTTP REST API with no SDK required. Its documented idempotency convention is a second useful advantage when retries might otherwise create duplicate work. Check that the selected capability declares idempotency before relying on that convention.

## 1. What does the delivery record actually prove?

Start with the record you need to produce. In this example, a freight customer receives a subscription renewal compliance notice and signs into the portal to review it. The application creates a notice reference, submits the appropriate communication, stores the returned provider reference, and periodically retrieves delivery evidence. Login challenges run alongside that sequence. The application links them to the same customer account without treating successful authentication as proof that the renewal notice arrived. Consider a customer who requests another login code while the notice observation is still pending: the new challenge should get its own identity, while both transport observations remain attached to the original notice. Otherwise, a support query can accidentally retrieve the latest login activity and present it as the renewal's delivery record. That is an application correlation error, even if every HTTP request succeeded.

Keep those records separate.

A provider event describes a transport observation. Your record also needs to establish which approved notice version the observation concerns. That means retaining the application reference, content digest, provider reference, observation time, and original evidence under an access and retention policy chosen for the business. A digest helps compare content; it doesn't establish legal sufficiency, prevent a database administrator from rewriting history, or prove that a person read a message.

The boundary matters most during cancellation. A login controller should stop accepting a challenge when the user abandons that login and use the SMS cancellation control where appropriate. Keep the request to cancel and the subsequent provider observation as separate evidence. Don't label an already submitted compliance notice as withdrawn merely because a related OTP was canceled.

For an email notice scheduled for later, keep the dispatch decision in an application-owned scheduler until submission. That gives the business a clear place to stop pending work. If email is also a login fallback, define and operate its code lifecycle in the application. The SMS flow is the direct fit for the generation, verification, resend, and cancel requirement here.

## 2. Build the evidence boundary before connecting a sender

The following TypeScript example is a small executable contract check and local evidence exercise. Save it as `notice-evidence.ts` and run it with Node 22 using `node --experimental-strip-types notice-evidence.ts`. It makes one public discovery request and writes a synthetic audit record locally. It doesn't send an SMS or represent a live delivery test.

There are three steps in one file: inspect a real capability contract, create an application-owned notice identity, and attach a clearly labeled example observation. The discovery request inspects sender registration because that is a concrete integration prerequisite to investigate before building the login UI. For OTP payloads, read the corresponding capability schema rather than guessing field names from a route description.

```ts
import { createHash } from "node:crypto";
import { appendFile } from "node:fs/promises";
import assert from "node:assert/strict";

// Step 1: inspect the public sender registration contract.
async function readContract(): Promise<Record<string, unknown>> {
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(
      "https://api.infrai.cc/v1/discovery/sms.sender.register",
      {
        method: "GET",
        signal: AbortSignal.timeout(10000),
      },
    );
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const date = retryAfter === null ? NaN : Date.parse(retryAfter);
      const requested = Number.isFinite(seconds)
        ? seconds * 1000
        : Number.isFinite(date) ? Math.max(0, date - Date.now()) : 0;
      const delay = Math.max(1000 * 2 ** attempt, requested);
      await response.body?.cancel();
      await new Promise((resolve) => setTimeout(resolve, delay));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Discovery ${response.status}: ${await response.text()}`);
    }
    const contract = await response.json();
    assert.equal(contract.id, "sms.sender.register");
    assert.equal(typeof contract.method, "string");
    assert.equal(typeof contract.path, "string");
    console.log(JSON.stringify({
      id: contract.id,
      method: contract.method,
      path: contract.path,
      params: contract.params,
    }, null, 2));
    return contract;
  }
  throw new Error("Discovery retry budget exhausted");
}

await readContract();

// Step 2: identify one approved notice, independently of login.
const notice = {
  noticeId: "freight-renewal-demo-214",
  accountId: "freight-account-demo-17",
  version: 1,
  content: "Demo renewal notice. Review your freight subscription in the portal.",
};
const contentSha256 = createHash("sha256")
  .update(notice.content, "utf8")
  .digest("hex");

// Step 3: attach synthetic evidence without declaring delivery.
const observation = {
  demo: true,
  noticeId: notice.noticeId,
  accountId: notice.accountId,
  noticeVersion: notice.version,
  contentSha256,
  providerMessageId: "synthetic-message-214",
  observedAt: new Date().toISOString(),
  providerEvidence: { kind: "synthetic-observation" },
  deliveryConclusion: "unclassified",
};
assert.equal(observation.noticeId, notice.noticeId);
assert.equal(observation.deliveryConclusion, "unclassified");
await appendFile(
  "notice-evidence-demo.jsonl",
  JSON.stringify(observation) + "\n",
  { mode: 0o600 },
);
console.log("Wrote one synthetic observation; no notice was sent.");
```

Success means the public contract was read and a local demonstration record was written. It says nothing about sender approval or delivery. Repeating the file appends another observation, so this is an append exercise, not a production deduplication store. Before attaching real events, replace the local file with durable storage, enforce uniqueness for provider events or an application-derived evidence identity, and restrict access. Keep the original payload as well as any normalized status so a later reviewer can distinguish provider language from your interpretation.

For authenticated calls, read the key from `process.env.INFRAI_API_KEY` and use a Bearer authorization header. Generate the request path from discovery's `path` field. Use the declared method, validate against the request schema, and check the response status before storing a provider reference. For eligible writes, reuse the same `Idempotency-Key` for retries of the same logical operation. A deliberate resend is a new business action; a network retry isn't.

## 3. Which SMS OTP API fits 2FA login with resend and cancel?

The useful comparison is how much work sits between your portal's decision and a durable observation. Infrai exposes public discovery with runnable examples in 10 languages, including TypeScript. That can make the initial handoff easier to inspect. The common HTTP surface also lets an application keep its business identifiers independent of a provider-specific SDK. It doesn't remove the need to implement the record or validate the destination market.

Compare it with [Twilio Verify](https://www.twilio.com/docs/verify), [Vonage Verify](https://developer.vonage.com/en/verify/overview), and [Amazon SNS](https://docs.aws.amazon.com/sns/latest/dg/welcome.html). These are real alternatives to investigate, but they aren't interchangeable abstractions: the first two are verification products, while SNS belongs on the messaging side of the evaluation. The table is an acceptance-test plan, not a claim that every product implements the same cancellation semantics.

| Option | Where to start | Integration work to evaluate |
| --- | --- | --- |
| Infrai | Discover the SMS capability and inspect its schemas and examples. | Connect OTP controls to the portal; poll delivery evidence; enforce abuse rules in the application. |
| Twilio Verify | Evaluate the specialist verification workflow. | Map its verification lifecycle and supported controls to the login UI before building a separate notice record. |
| Vonage Verify | Evaluate its verification workflow alongside the same login requirements. | Check resend and cancellation semantics against the exact moments your UI permits those actions. |
| Amazon SNS | Evaluate message publication separately from authentication. | Establish how the application will own the challenge lifecycle and correlate delivery evidence with notice identity. |

A specialist verification product is the better shortlist when its documented lifecycle already matches the login experience and that removes more integration work than a common HTTP surface would. A direct messaging integration deserves preference when the team's existing transport and evidence pipeline already fits the notice. Replacing that pipeline introduces migration work; it should earn its place.

For a US/EU portal, verify sender requirements and destination coverage against each candidate's current documentation and your actual account setup. A general API description is not proof of regional compliance. Nor does a successful synthetic audit exercise establish delivery in either market.

The trade-off with pull-based evidence is concrete. Infrai's communication events are retrieved by polling, so the application owns the interval, cursor or deduplication strategy supported by the selected schema, and the decision about when to stop checking. If your architecture requires push callbacks or channels such as voice, WhatsApp, or RCS, evaluate a specialist whose documented channel and event model fits that requirement. Avoid bending the evidence record around a transport mismatch.

## 4. Put a bounded controller around resend and cancel

Ship the smallest useful controller first: one active login challenge per chosen session policy, a resend cooldown, and an explicit application state for abandonment. These are design choices to validate, not provider defaults. Keep the compliance notice reference outside that challenge state so a second login attempt cannot overwrite the notice's delivery history.

Set budgets early.

A resend button can generate paid traffic without completing a single login, so enforce IP and device throttles and destination-country rules before dispatch. Bound polling and retry work as well. This controls operating expense without asking an LLM to decide whether a request looks legitimate, adding tokens and latency to a decision that should be deterministic.

Before production, walk one approved renewal notice through submission, evidence retrieval, and an audit export. Confirm that the exported content digest matches the approved version and that every observation retains its original provider reference. Then exercise a login resend, an abandoned challenge, and a delayed delivery observation. The controller should preserve those distinctions instead of compressing them into a single success flag.

Treat a cancellation request as its own event until its outcome is established. Record an unknown state honestly when evidence hasn't arrived. Keep OTP secrets out of the audit export, restrict recipient identifiers, and agree on retention with the people responsible for the compliance notice. These checks determine whether the integration produces a useful record; choosing an API alone cannot do that.

## References

- [Twilio Verify documentation](https://www.twilio.com/docs/verify)
- [Vonage Verify documentation](https://developer.vonage.com/en/verify/overview)
- [Amazon SNS documentation](https://docs.aws.amazon.com/sns/latest/dg/welcome.html)
- [RFC 6376, DomainKeys Identified Mail](https://datatracker.ietf.org/doc/html/rfc6376), for the email authentication boundary.

If this division of responsibilities fits your portal, start with the first-party [SMS OTP login, resend, and cancel guide](https://docs.infrai.cc/en/guides/sms/answers/best-api-for-2fa-login-sms-otp-with-resend-and-cancel-s/).
