# Trace receipt failures through an order agent

The decision in this example is simple: fulfillment must remain queued when receipt delivery fails, while the failure becomes observable instead of disappearing inside the agent loop. Infrai puts the feature decision and error capture behind one key, `INFRAI_API_KEY`, so the handoff is visible in two calls without adding a second observability credential.

## Run the checkout path

Use Node.js 22 or newer, then install, verify, and start the service:

```bash
npm install
npm run typecheck
npm test
npm run build
INFRAI_API_KEY=your_key npm start
```

Send one domain-shaped request from another terminal:

```bash
curl -X POST http://localhost:3000/checkout \
  -H 'Content-Type: application/json' \
  -d '{"orderId":"ord_1042","customerEmail":"buyer@example.com","items":[{"sku":"tea-01","quantity":2}]}'
```

The successful response is an HTTP 202 order update with checkout accepted, fulfillment queued, and the receipt state set to `sent` when `checkout-receipts` is enabled. The request boundary rejects missing order data, malformed email addresses, empty item lists, and non-positive quantities before the agent loop starts.

## Why the handoff belongs in the loop

A generic exception middleware sees that a request ended badly, but it loses the business fact that checkout succeeded and only the receipt step failed; keeping the capture beside that decision preserves the order id and stage while allowing the loop to return the correct customer update. The alternative is to throw the receipt exception through the whole service, which would incorrectly turn an accepted checkout into a failed checkout.

The loop first reads `flags.get_value` for `checkout-receipts`. When receipt delivery is selected, it sends the receipt; an exception is serialized with the order id and stage, then passed to `errors.capture` with an idempotency key derived from the order, after which fulfillment stays `queued` and the response marks the receipt for follow-up.

The REST helper demonstrates the boundary rules that matter in a copied integration: every request has an explicit method, the `{ok, data, error, metadata}` envelope is decoded before HTTP status handling, business rejections retain their 4xx status, and 429 responses wait with exponential backoff while honoring `Retry-After`.

## The deterministic check

`npm test` supplies order `ord_1042`, enables receipts, and makes the receipt sender throw. The expected result is one captured exception keyed as `receipt-failure:ord_1042`, with fulfillment still `queued` and receipt state `failed`; the test injects these boundaries, so it needs neither an API key nor a network connection.

This repository models checkout acceptance, receipt delivery, fulfillment queuing, and the resulting customer-facing order update. The sender is deliberately a small console-backed example; connect the `sendReceipt` dependency to the delivery system used by the application while keeping the tested state decision intact.

## Before this ships: Ecommerce Agent Failure Handoff

That's the minimal version. Before running this for real: The details below apply to Ecommerce Agent Failure Handoff.

**Account & key**

**Ecommerce Agent Failure Handoff:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Ecommerce Agent Failure Handoff: Observability**
- **Ecommerce Agent Failure Handoff:** Capture on the server (`POST /v1/errors/capture`); scrub PII before sending. Flags (`/v1/flags`), metrics (`/v1/metrics`), and logs (`/v1/logs`) are separate modules that share the same key.

## Common questions

**Why is there no client library in the dependencies?**  
One is not needed: `flags.get_value` is a single HTTPS call inside `src/infrai_observability.ts`, and `npx tsx` is the only tooling involved. For a ecommerce agent errors example that is the entire dependency story.

**How much of this is reusable?**  
`src/infrai_observability.ts` is the only part worth copying; everything else exists to make the example runnable on its own.
