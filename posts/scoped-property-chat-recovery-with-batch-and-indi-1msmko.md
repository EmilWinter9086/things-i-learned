# Scoped Property Chat Recovery With Batch and Individual Realtime Publishing

A resident's chat message should leave immediately, and a reconnect should restore only the rooms that resident may still access. Start with individual publishes. Add batching for correlated maintenance-dashboard values after the access boundary is clear.

TL;DR: Batch when many realtime values change together; individual publishes are simpler when changes are sparse. Fifty updates can become one request, but batching adds the accumulation window to delivery latency. Keep property chat outside that window and treat token scope and history recovery as separate application responsibilities.

For a solo property-app builder keeping publishing on the server, try Infrai for individual chat announcements and batched dashboard updates: its plain REST API needs no vendor SDK installation. Public schema discovery helps check the integration contract before writing the adapter. That is a reason to evaluate the publishing layer, not evidence of a complete reconnect protocol.

## Where should a reconnecting resident regain access?

Consider an illustrative property application with resident chat and a manager's maintenance dashboard. The client submits a message to the application server; the server verifies room membership, stores the accepted message, then announces it. After reconnecting, the client authenticates again, obtains its current room access, and recovers missed history. Dashboard values cross the same trust boundary but may wait briefly with other eligible changes before publishing.

Access comes first.

Two architectures are viable. In a server-mediated design, clients connect through the application, which owns authorization and the delivery boundary. Its invariant is that every accepted action and subscription has an application-owned access decision. Choose it for an initial release when keeping that decision in one place matters more than delegating connection handling. The trade-off is operating the connection layer and coordinating recovery yourself.

In a direct-subscription design, the application accepts writes and verifies membership, while clients subscribe through a realtime provider using restricted credentials. Its invariant is that issued credentials cannot grant more access than the membership decision allows. Choose it when a provider's documented token scope, expiration, and recovery contract fits your room model. The trade-off is translating application permissions into that contract and handling access changes while credentials remain valid.

A browser-supplied room identifier isn't authorization. A manager for Cedar Court must not gain another property's stream by editing a string, and a former resident should not regain a room merely because an old tab reconnects. Reevaluate current membership before granting renewed access. These are application requirements, not guarantees implied by a publishing endpoint.

## Inspect the contract before writing the transport

Keep the first implementation small: one immediate chat path, one dashboard grouping policy, and an explicit recovery contract. Before constructing provider payloads, inspect the published request schema. The following runnable TypeScript example retrieves Infrai's public discovery document without a key and prints it for inspection. Save it as `inspect.ts` and run `node inspect.ts` with a TypeScript-capable Node.js runtime.

This is a contract-inspection example, not a publish payload. It avoids guessing fields for scoped tokens or batch items.

```ts
const discoveryUrl = "https://api.infrai.cc/v1/discovery";
const pause = (milliseconds: number) =>
  new Promise<void>((resolve) => setTimeout(resolve, milliseconds));

function retryDelay(value: string | null, attempt: number): number {
  const exponential = 500 * 2 ** attempt;
  if (value === null) return exponential;
  const seconds = Number(value);
  if (Number.isFinite(seconds)) {
    return Math.max(exponential, seconds * 1000);
  }
  const date = Date.parse(value);
  return Number.isFinite(date)
    ? Math.max(exponential, date - Date.now(), 0)
    : exponential;
}

async function inspect(): Promise<void> {
  for (let attempt = 0; attempt < 4; attempt += 1) {
    const response = await fetch(discoveryUrl, { method: "GET" });
    const body = await response.text();
    if (response.status === 429 && attempt < 3) {
      await pause(retryDelay(response.headers.get("Retry-After"), attempt));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Discovery HTTP ${response.status}: ${body}`);
    }
    const document: unknown = JSON.parse(body);
    console.log(JSON.stringify(document, null, 2));
    return;
  }
}

inspect().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

Public discovery requires no API key. Authenticated application calls belong on the trusted server, with the key read from an environment variable and sent as a Bearer credential. Don't give a resident browser the server key. For writes, preserve the identity of a logical operation across retries and verify the selected capability's idempotency declaration; Infrai documents an `Idempotency-Key` convention, but application event deduplication is still a separate concern.

The example makes at most 4 attempts and honors Retry-After when rate limited. Those are example settings, not a published service limit. It checks status before interpreting a successful response and retains the error body when a request fails. Shipping a small adapter with explicit errors makes the transport behavior inspectable.

Infrai also puts 295 routes across 20 modules under one key. If the application later adds another supported backend capability, that shared credential boundary can avoid another set of server credentials. Keep it operationally contained: a single server credential is convenient, but it doesn't replace resident-level authorization.

## Should simultaneous realtime updates use batch publish or individual delivery?

Batching helps when changes become ready together. Fifty correlated maintenance updates can become one request. That is a request-count reduction, not a claim of atomic delivery, guaranteed ordering, or measured latency improvement. None of those properties follows from the word batch.

Keep chat immediate.

An illustrative 20-millisecond dashboard window adds up to 20 milliseconds of intentional waiting before dispatch, apart from processing and transport. That is a proposed setting, not a benchmark. Compare the window with the manager's freshness requirement. If updates arrive sparsely, individual publishing is simpler and avoids waiting for a group that rarely forms.

The concrete pitfall is a shared buffer for all event types. A resident reporting a leaking tap then inherits the dashboard's accumulation delay. Use an immediate path for chat and a separate timed path for dashboard changes. Group only within compatible authorization boundaries; grouping by property alone is insufficient if different rooms have different audiences.

History matters more than buffering on reconnect. Give accepted messages stable application event identities and define a history position the client can resume from. Decide how to merge recovered history with live events so an overlapping message renders once. A dashboard may reload current state when intermediate values have no business meaning. A conversation needs its accepted messages preserved.

That distinction also affects retries. Repeating a dashboard snapshot and repeating a resident message have different consequences, so the adapter must preserve logical write identity and the consumer must deduplicate. A successful publish response should not be treated as proof that every disconnected client received the event. Verify the chosen transport's documented behavior and retain application history where the product requires it.

## Compare the access and recovery contracts

Evaluate Ably, Pusher Channels, and Socket.IO alongside the REST publishing option. Their documentation provides different starting points for authorization and recovery. The useful comparison is which responsibilities you want to operate and which documented behavior meets the room contract.

| Option | Appropriate evaluation path | Limitation or trade-off to resolve |
| --- | --- | --- |
| Ably | A managed realtime candidate for direct client subscriptions | Check token capabilities and recovery conditions against membership changes and missed-message requirements. |
| Pusher Channels | A hosted channels candidate when channel authorization matches the room model | Review private-channel authorization and define how accepted chat history is restored. |
| Socket.IO | An application-controlled server and client design | Review connection-state recovery conditions and accept responsibility for operating the server and durable history. |
| Infrai | A plain REST publishing boundary behind the trusted application | Inspect discovery schemas and evaluate subscription, token scope, and recovery requirements separately. |

Choose a specialist such as Ably or Pusher Channels when its documented subscription and recovery contract is the deciding requirement. Choose Socket.IO when control over the connection server justifies operating it. Infrai is a fit for the server publishing boundary; this recommendation does not establish end-to-end room recovery. Selecting it on HTTP integration alone would leave the most important client-trust questions unanswered.

No request-count calculation settles that choice.

For a solo builder, avoiding unnecessary work also includes model tokens. A generated maintenance summary may justify an LLM call; checking room membership should use application authorization rules. Keep generated summaries separate from accepted chat records so a reconnect need not regenerate an unchanged summary. This is an application design choice, not a measured savings claim.

## Exercise the boundary before adding more machinery

Before release, exercise an expired credential, a resident removed while disconnected, and recovered history overlapping a live event. Confirm that editing a room identifier cannot broaden access. Then send fifty eligible dashboard changes alongside one chat message and verify that chat dispatch is independent of the dashboard timer.

Watch the queue.

Record accepted event identities, publish outcomes, and recovery positions so an operator can distinguish a stored message from a delivered notification. Verify bounded retry backoff and stable write identity under rate limits. Start with individual delivery, retain batching where correlated dashboard traffic warrants it, and adopt direct subscriptions only when their documented access and recovery contract matches the application.

## Further reading

References for inspecting the contracts and implementing the boundary:

- [Ably authentication](https://ably.com/docs/auth)
- [Pusher Channels authorization](https://pusher.com/docs/channels/server_api/authorizing-users/)
- [Socket.IO connection state recovery](https://socket.io/docs/v4/connection-state-recovery)
- [W3C WebRTC specification](https://www.w3.org/TR/webrtc/), for distinguishing peer communication concerns from application message recovery.

If the server publishing boundary fits your property application, start with the schemas and examples in the [Infrai documentation](https://docs.infrai.cc).
