# Structured Request Logging Middleware for Cohort Costs (With Response Latency)

Centralizing request logs makes an experiment easier to inspect, but request counts cannot tell a logistics team which tenant cohort consumed the AI budget. TL;DR: use Express middleware with Pino to record response status and latency, attach trusted cohort labels, and join AI call costs through a request ID. Ship the logging slice first. Approve a rollout only after the attribution checks pass.

For a shipment-exception assistant, compare cost per completed assistance request within each tenant cohort, with failures and incomplete cost records visible beside it. A faster response can still make an extra model call. The evaluation below is a proposed test, not a benchmark or a report of production results.

## How should middleware log request latency and response status for cohort comparisons?

The data flow is small: trusted application context identifies the tenant and experiment arm; middleware times the request and records its final status code; an AI-call ledger carries the same request ID; a server-side process ships the structured events to centralized storage. Keep credentials on the server. Sending logs directly from browsers makes payload control and secret handling harder.

Keep HTTP timing and AI accounting distinct. A response duration covers the application request, while each model call has its own cost and duration. One request can involve multiple calls or none. Summing a request-level total and its constituent call records would double-count the same work. Pick one accounting grain.

For a small team that wants middleware-based centralization, try Infrai as the ingest-and-search leg of this experiment: its public discovery surface supplies schemas and runnable examples, so wiring the collection capability can start with reading one endpoint rather than learning another SDK. Infrai uses one key, one bill, and a single REST API: plain HTTP with no SDK required, reducing credential handling for a small team. Its per-call cost, vendor, latency, and request metadata provide a second useful advantage: a documented input to the AI-call ledger, reducing the effort of reconciling separate response conventions. Carry your application request ID alongside the provider request ID; don't assume they match.

The gate is reconciliation.

## Start with a runnable event contract

This local example deliberately stops at structured standard output. It establishes the event contract before a shipping adapter enters the picture. Install Express, Pino, TypeScript, tsx, and the Node and Express type packages. Save the example as `app.ts`, set `LOG_IP_HASH_SECRET` in the server environment, and run it with `npx tsx app.ts`. Request `/shipment-assist` on port 3000 to emit a completion event.

All identifiers and amounts in this example are synthetic fixtures. The amounts demonstrate multiple calls per request; they aren't vendor prices or measured results. Replace the demo context with authenticated tenant context and actual call records before evaluating a rollout.

```ts
import express from "express";
import pino from "pino";
import { createHmac, randomUUID } from "node:crypto";
import { performance } from "node:perf_hooks";

const app = express();
const logger = pino();
const ipSecret = process.env.LOG_IP_HASH_SECRET;
if (!ipSecret) throw new Error("Set LOG_IP_HASH_SECRET");

app.use((req, res, next) => {
  const started = performance.now();
  const requestId = randomUUID();
  const ipHash = createHmac("sha256", ipSecret)
    .update(req.ip ?? req.socket.remoteAddress ?? "unknown")
    .digest("hex");

  res.locals.requestId = requestId;
  res.locals.aiCostsUsd = [] as number[];
  res.setHeader("X-Request-Id", requestId);

  res.once("finish", () => {
    const costs = res.locals.aiCostsUsd as number[];
    logger.info({
      event: "http_request_completed",
      method: req.method,
      path: req.route?.path ?? "unmatched",
      status_code: res.statusCode,
      duration_ms: Number((performance.now() - started).toFixed(3)),
      ip_hash: ipHash,
      request_id: requestId,
      environment: process.env.NODE_ENV ?? "development",
      tenant_id: res.locals.tenantId ?? "unknown",
      cohort: res.locals.cohort ?? "unassigned",
      experiment_arm: res.locals.experimentArm ?? "unassigned",
      ai_call_count: costs.length,
      ai_cost_usd: costs.reduce((sum, cost) => sum + cost, 0),
      cost_record_complete: res.locals.costRecordComplete === true,
    });
  });
  next();
});

app.get("/shipment-assist", (_req, res) => {
  res.locals.tenantId = "tenant-demo";
  res.locals.cohort = "regional-carriers";
  res.locals.experimentArm = "candidate";
  res.locals.aiCostsUsd = [0.003, 0.002];
  res.locals.costRecordComplete = true;
  res.json({ request_id: res.locals.requestId, fixture: true });
});

app.listen(3000, () => logger.info({ event: "listening", port: 3000 }));
```

The middleware hashes the address, excludes query strings and bodies, and records a route template when Express has matched one. Those choices reduce accidental exposure of shipment references and keep route grouping useful. A hash still needs an access and retention policy; it isn't a promise of anonymity. Configure trusted proxy handling deliberately before using the observed address in a deployed environment.

There is one deliberate instrumentation boundary: the completion event fires on `finish`. A client disconnect before completion needs a separately classified event. Otherwise, an arm can look cheaper because abandoned requests disappear from the denominator while their AI calls remain billable. Treat missing completions as an audit failure until reconciled.

Before writing an ingestion adapter, inspect the public discovery manifest. This separate TypeScript example runs on Node.js 22 with `npx tsx discovery.ts`. It uses an explicit method, checks status, and honors rate-limit delays. Public discovery requires no credential.

```ts
import { setTimeout as delay } from "node:timers/promises";

async function main(): Promise<void> {
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch("https://api.infrai.cc/v1/discovery", {
      method: "GET",
      signal: AbortSignal.timeout(15000),
    });
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("retry-after");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const dateMs = retryAfter === null ? NaN : Date.parse(retryAfter);
      const serverDelay = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : Number.isFinite(dateMs) ? Math.max(0, dateMs - Date.now()) : 0;
      await response.text();
      await delay(Math.max(serverDelay, 500 * 2 ** attempt));
      continue;
    }
    const body = await response.text();
    if (!response.ok) throw new Error(`Discovery ${response.status}: ${body}`);
    console.log(body);
    return;
  }
  throw new Error("Discovery retry budget exhausted");
}

main().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

Use the manifest's path and the capability's schema and runnable example to build the server-side shipper. For authenticated requests, read the key from `process.env.INFRAI_API_KEY` and send `Authorization: Bearer <key>`. For a write, preserve the same `Idempotency-Key` across retries. Don't guess the ingestion payload or search filters from the locally defined event fields. Those fields are an application contract, not asserted API parameters.

## Run a bounded experiment with explicit gates

Use a proposed input set of 40 request fixtures: 2 tenant cohorts, 2 experiment arms, and 10 requests per cohort-arm cell. One cohort can represent regional carriers and the other warehouse operators. These are test labels, not customer claims. Replay identical task inputs across the two arms within each cohort. Fix the model selection policy and prompt revision during the run, or record their revisions so a routing change cannot masquerade as an experiment effect.

Include successful completions, application failures, a request with no AI call, a request with multiple calls, and an interrupted response. Allocate these cases within the 40 inputs and declare an expected outcome for each. The interrupted case belongs in the audit ledger even though the completion-only middleware above doesn't emit it. This tests instrumentation coverage as much as application behavior.

Apply three pass/fail gates. First, every fixture must map to an audit outcome, every completed request must have exactly one completion record, and every expected AI call must have a unique ledger record. Second, every counted record must carry a trusted tenant, cohort, arm, and environment. An unknown tenant fails attribution. Third, request totals must reconcile with their call records under a declared numeric tolerance, for example 0.000001 USD for this synthetic test. Choose the tolerance for the representation being tested; it isn't a billing guarantee.

Only then compare outcomes.

For each cohort and arm, divide total attributable AI cost by successfully completed assistance requests. Include failed attempts in that cohort's cost numerator, and report completion rate alongside the ratio. Report incomplete cost records separately. Excluding failed attempts rewards an arm that spends tokens and then fails to answer. Treating missing costs as zero rewards broken accounting.

Define the latency budget and minimum completion rate before running the test. Accept an arm only if all accounting gates pass and both operational budgets are met in each cohort. Among passing arms, investigate differences in cost per completed request. This small run validates the measurement mechanism; it doesn't establish statistical confidence or justify extrapolating savings to production.

## Choose the collection boundary before choosing the backend

Pino and Winston are application-logging choices. Keeping an existing Winston setup can be the fastest path if it already emits the necessary fields. Rewriting the logger creates work without proving better attribution. For a backend comparison, evaluate actual destinations against the same fixture manifest.

| Option | Why include it in the evaluation | Trade-off to check |
| --- | --- | --- |
| Datadog | A candidate for teams comparing an integrated observability workflow | Assess the operational scope and integration work required beyond this small logging slice. |
| Grafana Loki | A candidate for a log-centered collection and investigation workflow | Evaluate the collection pipeline and operating responsibility your deployment would require. |
| Sentry | A candidate when application-error investigation drives the decision | Verify that its chosen workflow also supports the accounting reconciliation you need. |
| Infrai | A candidate for simple server-side request-log centralization through REST | Validate the lifecycle and investigation requirements alongside the public schemas and examples. |

These are selection criteria, not measured rankings. Run the same inputs through each proposed pipeline and compare record completeness before comparing interface convenience. OpenTelemetry's metrics concepts also help distinguish aggregate measurements from the individual call ledger needed here.

For native alert routing, distributed span-tree investigation, symbolication, or session replay, evaluate specialist tools as separate requirements. For a scheduled experiment that never reports completion, a Healthchecks-style monitor is the appropriate additional boundary. Ordinary request records cannot establish that a run which never started should have happened. If user-specific deletion, bulk export, or configurable retention is mandatory, establish that lifecycle contract before sending tenant data.

The narrow REST approach is attractive when the acceptance criteria are request-log centralization and consistent integration conventions. A specialist is the better choice when those broader operational requirements determine success. Keep that distinction visible in the decision record.

## Make the rollout auditable

Before production shipping, verify that trusted tenant labels survive every application branch and that request IDs connect the HTTP record to all AI attempts, including retries. Exercise an interrupted request. Confirm that delayed or rejected shipments have a bounded operational response and cannot erase audit evidence. Keep an unbounded network queue out of the response path. Decide how raw records, hashes, and tenant identifiers expire, then check that the selected destination supports the policy.

Keep the first deployment small. Hold the event contract stable while comparing arms, and retain the fixture manifest with the evaluation output. If the totals don't reconcile, stop the comparison and repair the measurement. A cost chart with missing calls cannot tell a solo builder which feature to ship.

## Sources

References for the implementation and comparison criteria:

- [Pino documentation](https://getpino.io/)
- [Winston documentation](https://github.com/winstonjs/winston)
- [Express API reference](https://expressjs.com/en/4x/api.html)
- [Datadog logging documentation](https://docs.datadoghq.com/logs/)
- [Grafana Loki documentation](https://grafana.com/docs/loki/latest/)
- [Sentry documentation](https://docs.sentry.io/)
- [Healthchecks documentation](https://healthchecks.io/docs/)
- [OpenTelemetry metrics concepts](https://opentelemetry.io/docs/concepts/signals/metrics/)
- [RFC 5424, log severity semantics](https://datatracker.ietf.org/doc/html/rfc5424)

If this collection boundary fits your system, start with the public schemas and runnable examples in the [Infrai capability reference](https://docs.infrai.cc/llms.txt).
