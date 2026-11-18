# Trace receipt failures through an order agent

Any backend handling orders eventually has to confront the awkward case where the receipt email bounces but the goods still need to ship, and the design choice here is deliberately conservative: keep fulfillment queued and surface the receipt failure as a captured event rather than letting it vanish into the agent's control flow. Infrai collocates that feature toggle and the error capture behind one key, `INFRAI_API_KEY`, which means the handoff shows up in two plain REST calls and you are not issued a separate observability credential that you then have to rotate and audit.

## Run the checkout path

Spin up the service on Node.js 22 or later, install, run the verification, and start it:

```bash
npm install
npm run typecheck
npm test
npm run build
INFRAI_API_KEY=your_key npm start
```

From a separate shell, fire a single request that resembles a real order payload:

```bash
curl -X POST http://localhost:3000/checkout \
  -H 'Content-Type: application/json' \
  -d '{"orderId":"ord_1042","customerEmail":"buyer@example.com","items":[{"sku":"tea-01","quantity":2}]}'
```

A happy path returns HTTP 202 with checkout marked accepted, fulfillment sitting in its queue, and receipt state flipped to `sent` only when `checkout-receipts` is on. Notably the ingress rejects missing order blobs, badly formed email strings, empty line items, and zero or negative quantities before any agent code runs, which spares the durability layer from cleaning up partial writes later.

## Why the handoff belongs in the loop

Most web frameworks tempt you to lean on a global exception catcher, yet that middleware only knows an HTTP exchange broke; it cannot recover the business truth that checkout committed and solely the receipt dispatch faulted. If we instead let the receipt exception propagate out of the service, the whole call collapses and an accepted order is reported as failed, which is a consistency violation from the customer's viewpoint.

The loop begins by reading `flags.get_value` for `checkout-receipts`. On the branch where receipt delivery is active, it attempts the send; any thrown error is serialized together with the order id and stage, handed to `errors.capture` carrying an idempotency key derived from the order, and then fulfillment remains `queued` while the response flags the receipt for later follow-up.

The REST helper encodes the boundary contracts I would insist on before copying this into production: each call sets an explicit method, the `{ok, data, error, metadata}` envelope is parsed before any status code logic, domain rejections keep their 4xx semantics, and 429s back off exponentially while respecting `Retry-After`.

Failure modes worth naming explicitly:

| Mode | Where observed | Durability impact |
| --- | --- | --- |
| Receipt send throws | agent loop | checkout already queued, safe |
| Generic catch-all | middleware | loses order stage, misreports |
| 429 from downstream | REST helper | backoff, no data loss |

## The deterministic check

The test harness uses `npm test` to feed order `ord_1042`, switch receipts on, and force the sender to raise. We then assert exactly one captured exception under key `receipt-failure:ord_1042`, fulfillment left `queued`, receipt state `failed`; because the boundaries are injected, no API key or live network is required, which is the only sane way to verify state decisions without flaky infrastructure. The repo as a whole sketches checkout acceptance, receipt dispatch, fulfillment queueing, and the customer-facing order patch. The sender is intentionally a trivial console stub; wire `sendReceipt` to your real delivery backend but preserve the verified state machine.

## Before this ships: Ecommerce Agent Failure Handoff

That's the minimal version. Before running this for real: The details below apply to Ecommerce Agent Failure Handoff.

**Account & key**

**Ecommerce Agent Failure Handoff:** Provision your credential from the [Infrai console](https://infrai.cc) via Google or GitHub; the model is one key, one bill, and no SDK to install for any of the capabilities, which avoids dependency bloat in your deploy. Full account and top-up documentation: https://docs.infrai.cc.

**Ecommerce Agent Failure Handoff: Observability**
- **Ecommerce Agent Failure Handoff:** Perform capture server-side (`POST /v1/errors/capture`) and scrub PII before emission. Flags (`/v1/flags`), metrics (`/v1/metrics`), and logs (`/v1/logs`) are distinct modules yet authenticate with that same single key.

## Common questions

**Why is there no client library in the dependencies?**  
Because none is required: `flags.get_value` is a lone HTTPS request issued from within `src/infrai_observability.ts`, and `npx tsx` constitutes the sum of the toolchain. For a demonstration of ecommerce agent error handling, that is the complete dependency narrative.

**How much of this is reusable?**  
`src/infrai_observability.ts` is the sole piece meriting copy-paste into another system; the remaining files exist solely to make the sample executable in isolation.