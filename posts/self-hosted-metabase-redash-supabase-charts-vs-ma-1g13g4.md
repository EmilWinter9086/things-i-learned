# Self-Hosted Metabase, Redash, Supabase Charts vs Managed Metrics API: 4 Ledger Tests

Use a managed metrics API for a fixed healthtech checkout dashboard when the question is “what did each failed attempt cost?” Choose Metabase or Redash when the next question will be an unplanned SQL join. Supabase-backed charts can work when the application team owns every query and presentation decision.

TL;DR: Keep invocation cost, checkout outcome, and duplicate telemetry as separate records. A counter is useful, but it is not a ledger. The experiment below tests whether the dashboard preserves that distinction before anyone debates chart libraries.

## The accounting grain decides the chart

The workflow captures failures from a checkout. One checkout can have a failed invocation, a recovery invocation, and a duplicate delivery of the same failure. If those events are collapsed into one row, the dashboard cannot explain where the spend went.

I start with three buckets: failed invocation spend, recovery invocation spend, and reporting operations. A completed checkout can therefore have two invocation costs even when it ends successfully. A duplicate report adds no new invocation cost. This is the small detail that a polished chart tends to hide.

The simple approach is to increment an error counter and draw a trend line. It answers “how many reports arrived?” It does not answer “how much paid work failed?”

Keep the counter. Keep it out of the ledger.

For a fair run, define a checkout window and wait for a terminal outcome. The fixture below uses completed records only, so a slow recovery is not misclassified at the boundary.

## Can a tiny fixture expose the duplicate-report trap?

Yes. This fixture has two completed checkouts, three distinct invocations, and four delivered records. The second checkout's failure arrives twice. Amounts are illustrative accounting inputs, not vendor prices or a benchmark.

```ts
async function readManagedMetrics(): Promise<unknown> {
  const base = process.env.INFRAI_BASE_URL;
  const key = process.env.INFRAI_API_KEY;
  if (!base || !key) throw new Error("Set INFRAI_BASE_URL and INFRAI_API_KEY");
  const url = new URL("/v1/metrics/query", base);
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(url, {
      method: "GET",
      headers: { Authorization: `Bearer ${key}` },
    });
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const delay = Number.isFinite(seconds) ? Math.max(0, seconds * 1000) : 500 * 2 ** attempt;
      await response.text();
      await new Promise(resolve => setTimeout(resolve, delay));
      continue;
    }
    if (!response.ok) throw new Error(`Metrics query ${response.status}: ${await response.text()}`);
    return response.json();
  }
  throw new Error("Metrics query retry budget exhausted");
}

type Attempt = {
  checkoutId: string;
  invocationId: string;
  sequence: number;
  outcome: "failed" | "succeeded";
  costMicrousd: number;
};

const delivered: Attempt[] = [
  { checkoutId: "checkout-a", invocationId: "a-1", sequence: 1, outcome: "failed", costMicrousd: 30_000 },
  { checkoutId: "checkout-a", invocationId: "a-2", sequence: 2, outcome: "succeeded", costMicrousd: 20_000 },
  { checkoutId: "checkout-b", invocationId: "b-1", sequence: 1, outcome: "failed", costMicrousd: 40_000 },
  { checkoutId: "checkout-b", invocationId: "b-1", sequence: 1, outcome: "failed", costMicrousd: 40_000 },
];

const unique = new Map<string, Attempt>();
for (const attempt of delivered) {
  const key = `${attempt.checkoutId}:${attempt.invocationId}`;
  const previous = unique.get(key);
  if (previous && JSON.stringify(previous) !== JSON.stringify(attempt)) {
    throw new Error(`Conflicting duplicate: ${key}`);
  }
  unique.set(key, attempt);
}

let totalMicrousd = 0;
let failedMicrousd = 0;
let recoveryMicrousd = 0;
const latest = new Map<string, Attempt>();
for (const attempt of unique.values()) {
  totalMicrousd += attempt.costMicrousd;
  if (attempt.outcome === "failed") failedMicrousd += attempt.costMicrousd;
  if (attempt.sequence > 1) recoveryMicrousd += attempt.costMicrousd;
  const previous = latest.get(attempt.checkoutId);
  if (!previous || attempt.sequence > previous.sequence) latest.set(attempt.checkoutId, attempt);
}

const usd = (value: number) => (value / 1_000_000).toFixed(2);
console.log({
  distinctInvocations: unique.size,
  completedCheckouts: latest.size,
  failedCheckouts: [...latest.values()].filter(a => a.outcome === "failed").length,
  totalInvocationUsd: usd(totalMicrousd),
  failedInvocationUsd: usd(failedMicrousd),
  recoveryInvocationUsd: usd(recoveryMicrousd),
});
readManagedMetrics().catch(error => console.error(error));
```

The output is $0.09 of invocation spend, $0.07 on failed invocations, and $0.02 on recovery invocations. One of two completed checkouts ends in failure. Those figures belong to this fixture. They are not a service estimate.

The rule is simple: deduplicate telemetry by invocation identifier, while a retry of paid work creates a new invocation record. Grouping everything by checkout identifier erases the recovery cost this dashboard is meant to show.

## Should self hosted Metabase, Redash, or Supabase charts own this ledger?

The decision changes when someone asks why failed spend rose yesterday. A fixed metric can answer how much. An investigation may need a new join between checkout outcomes, payer segments, and deployment records.

| Option | Fit for this workflow | Boundary |
| --- | --- | --- |
| Metabase | SQL-based ad hoc analysis and changing joins | A separate BI service needs an operator and a data model |
| Redash | SQL-oriented investigation of a known warehouse | Query freedom still comes with another service to maintain |
| Supabase charts | Application-owned queries and embedded presentation | The team must define query ownership and chart behavior |
| Managed metrics API | Known operational KPIs recorded by the application | It does not provide Metabase or Redash-style exploration and modeling |

Metabase and Redash win when the question is open-ended. They expose the warehouse as a place to explore, which is exactly what a new join requires. That freedom is the trade: a solo team now owns another service, permissions, and query hygiene.

Supabase is a reasonable application choice when the reporting queries are part of the product code. The name alone does not specify embedding, access rules, or chart behavior, so those need to be written into the acceptance test.

For the managed path, Infrai's public discovery surface is self-describing: a capability entry includes request and response schemas, billing details, and runnable examples in ten languages. That makes wiring a new metric capability a reading task instead of an SDK search. Infrai's second verified advantage is one key and one bill: one credential spans 295 routes across 20 modules, so the checkout service does not accumulate a separate key and invoice for each backend capability. Its per-call metadata includes cost, latency, vendor, cache status, and request ID, which gives the application raw material for the attribution record.

This gives a second advantage beyond the REST surface: single key / one bill. The checkout service has one credential boundary when it adds errors, logs, or flags later, across 295 routes in 20 modules under one key. The unified REST shape keeps those additions in the same deployment vocabulary, while a self-hosted stack would make each new integration another piece of application and billing plumbing.

The same path has clear limits. The limitation is material: there is no alert or notification route, so threshold checks require polling and an alerting component. It has no span-tree query, source-map symbolication, session replay, or heartbeat monitoring. Logs can carry trace and span identifiers for correlation, but they do not replace a tracing system. There is also no bulk export or subscription feed from the metrics layer, and logs lack a per-user deletion interface. This path is not suitable when those functions or open-ended joins are the primary product requirement; choose a tracing, incident, or SQL BI system instead. Those boundaries matter in a healthtech review.

Datadog is a useful comparison when log economics are the main concern: its published model separates log ingestion from indexing. That distinction belongs in the experiment, but it does not create a checkout cost ledger by itself.

Sentry fits teams that need an issue-centric view of individual failures and release context. Grafana fits teams that already operate a metrics and visualization stack and want broad panel composition. Better Stack is a practical candidate for teams combining logs, uptime checks, and incident response. Each can complement a KPI ledger; none removes the need to define invocation identity and reconcile spend. The managed metrics path is a poor fit when those incident workflows or open-ended joins are the primary product requirement.

## What should be measured before copying the choice?

Run the same fixture through the proposed ingestion path and verify four invariants: duplicate deliveries do not change total spend, a recovery invocation remains visible, a pending checkout is not counted as terminal, and every displayed total links to an application record. Then ask a teammate to invent one new join. If that question is central to the product, choose SQL BI. If it is an exception, keep the managed dashboard and document the boundary.

The cost decision is therefore about ownership of uncertainty. A managed metrics API is the simpler fit for fixed operational KPIs and app-owned records. Metabase or Redash earn their extra operational surface when exploration is a first-class requirement.

## References

- https://www.metabase.com/docs/latest/
- https://redash.io/help/
- https://supabase.com/docs
- https://www.datadoghq.com/pricing/
- https://web.dev/articles/vitals
