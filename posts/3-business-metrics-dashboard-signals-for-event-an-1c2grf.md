# 3 Business Metrics Dashboard Signals for Event Analytics and Custom API Decisions

Restore visibility into missing lesson material with a scheduled-run ledger and a deadline check. TL;DR: compare event analytics with a custom metrics API by asking which can distinguish an overdue import from a successful import that legitimately produced nothing. Use 3 signals: the expected schedule, terminal execution status, and committed result count. A simple business metrics dashboard needs that distinction before it needs another chart.

For an edtech application importing material for an LLM feature, the useful question is whether scheduled work produced usable results on time. The design below treats alert noise as a contract problem. All times and counts are illustrative policy inputs, not measured performance.

## Start with an expected run and a small evaluator

The scheduler records an expected import before dispatching it. The worker records a terminal outcome after processing, with a count of results committed to the destination. A separate evaluator joins those records against the current time; the dashboard and alert sender consume its decision. This gives a missed dispatch something visible to leave behind, even when no worker emits an event.

This complete TypeScript example uses milliseconds from an arbitrary test origin. The 5-minute allowance is a sample policy, not a default for every school or feed.

```ts
type ExpectedRun = {
  id: string;
  dueAt: number;
  graceMs: number;
  minimumResults: number;
};

type TerminalRun = {
  id: string;
  finishedAt: number;
  status: "succeeded" | "failed";
  committedResults: number;
};

type Decision = {
  state: "waiting" | "healthy" | "alert";
  reason: string;
};

function evaluate(
  expected: ExpectedRun,
  terminal: TerminalRun | undefined,
  now: number,
): Decision {
  const deadline = expected.dueAt + expected.graceMs;
  if (now < deadline) {
    return { state: "waiting", reason: "deadline not reached" };
  }
  if (!terminal || terminal.id !== expected.id) {
    return { state: "alert", reason: "terminal record missing" };
  }
  if (terminal.status === "failed") {
    return { state: "alert", reason: "execution failed" };
  }
  if (terminal.finishedAt > deadline) {
    return { state: "alert", reason: "completed after deadline" };
  }
  if (terminal.committedResults < expected.minimumResults) {
    return { state: "alert", reason: "too few committed results" };
  }
  return { state: "healthy", reason: "result obligation met" };
}

const minute = 60_000;
const expected: ExpectedRun = {
  id: "lesson-feed-slot-42",
  dueAt: 10 * minute,
  graceMs: 5 * minute,
  minimumResults: 1,
};
const terminal: TerminalRun = {
  id: expected.id,
  finishedAt: 12 * minute,
  status: "succeeded",
  committedResults: 0,
};
console.log(evaluate(expected, terminal, 16 * minute));
```

The result is an alert for too few committed results. Change the minimum to 0 for a slot that permits an empty import and the same completion becomes healthy. Remove the terminal record and the decision changes to a missing execution outcome. These are different reasons to investigate, even if the dashboard shows the same zero.

This evaluator preserves a deadline breach after late completion. Store the breach as history and track current recovery separately; otherwise eventual success can erase evidence that lesson material arrived too late. The example stops before persistence and notification delivery. Define those contracts before deployment.

## Can a custom metrics API provide a business dashboard alternative to event analytics?

Compare the evidence each approach can carry. Event analytics can represent completion as an event. A query-backed dashboard can calculate results from destination records. A custom metrics API can expose the expected-run evaluation directly as an alternative evidence contract. For each approach, establish whether the source represents dispatched work, completed work, or committed business results.

A completion event is useful for a timeline, but its contract must say when it is emitted. If it precedes the destination commit, it proves less than this alert needs. A query over stored lessons answers what exists, but without a schedule ledger it cannot explain which missing run should have created new material. A custom endpoint can encode that join, at the cost of owning validation, freshness, access control, and maintenance. None of these choices removes the need to model expected work.

Count the right thing.

For this design, count newly committed results attributed to one logical scheduled run. Retried attempts share that run identifier. Keep attempt counts as diagnostic detail; adding their result counts together would make duplicate delivery look like extra lesson material. Retain raw identifiers in the ledger and expose aggregate counts by bounded dimensions such as feed class and outcome. A per-lesson dashboard series adds detail this decision does not use.

The trade-off is explicitness versus upkeep. A small API response with a deadline, evaluated state, and freshness timestamp gives the consumer a narrow contract. It also creates code to maintain. If the existing query layer can express and test that contract, introducing another service offers little benefit for this job. Ship the smaller surface. You don't need another service merely to display the same decision.

## Tune silence before tuning charts

Start with the calendar. A weekday feed, a paused course, and a feed that imports only changed lessons should not all promise one new result every night. Record an expected slot only when its schedule calls for one. Set the minimum from the feed's actual obligation.

There is a specific trap here: suppressing alerts whenever the count is zero makes legitimate emptiness and missing execution indistinguishable. Represent a permitted empty result through the expected-run policy instead. If the policy cannot establish whether new content was due, display that uncertainty as an unresolved expectation and assign someone to define it. Inventing a minimum only moves noise into the notification channel, where the next real failure has to compete for attention.

Budget retries separately.

The Builders' Library article explains that retries can increase load during failures, that side effects require attention to idempotency, and that backoff with jitter helps spread retry activity. Apply those considerations to import attempts and alert delivery separately. Keep the import retry allowance inside the deadline policy, and make replaying a logical import safe before enabling automatic retries. Repeating an LLM transformation unnecessarily would spend tokens without improving this signal.

Do not derive business urgency directly from log severity. RFC 5424 defines severity values from Emergency through Debug; those values describe message severity, not a scheduled import's obligation. Preserve logs for diagnosis while evaluating missing work against its schedule. One failed attempt followed by a timely successful commit can satisfy this policy. Repeated failed attempts without terminal success cannot.

An old healthy decision should never imply that the evaluator is still running. Give that process a separate freshness check and label stale dashboard evidence explicitly. Group notifications by logical run and state transition so polling every minute does not send the same alert every minute. The sample is stateless; persistent notification deduplication belongs in the consumer, with a retry-safe key for each transition.

## Put the policy through a release rehearsal

Before enabling notifications, exercise missing terminal records, permitted empty imports, unexpected empty imports, failed executions, and late completions. Test the exact deadline boundary too. Keep the clock injectable, as above, so tests do not wait for a real schedule. Validate timestamps and nonnegative integer counts at ingestion; the typed example assumes valid records.

Then rehearse the integration. Stop the worker and confirm that an expected slot still appears. Replay a completion and verify that neither results nor notifications double. Delay the evaluator and confirm that the dashboard reports stale evidence. Run the policy without paging first, inspect proposed alerts against the feed calendar, and adjust expectations before widening its reach. Version the policy so a threshold change does not silently rewrite old decisions.

Keep the operational checklist short enough to use during release: confirm who owns each feed, where its schedule is defined, how retries share an identifier, what proves the destination commit, and who receives an overdue result alert. Confirm recovery too. A responder needs the expected slot, its terminal outcome, and whether a late import has restored usable material.

For a small edtech team, retain the evidence needed to review false alarms. Add richer event exploration when there is a concrete question it will answer. The dashboard earns its place by making a missed obligation visible and a permitted quiet period uneventful.

## Further reading

References for log severity semantics and retry behavior:

- RFC 5424, The Syslog Protocol: https://datatracker.ietf.org/doc/html/rfc5424
- Timeouts, retries, and backoff with jitter: https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/
