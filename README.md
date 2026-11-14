# Put marketplace handoffs and platform usage on one chart

This small Node service takes an order handoff, checks seller assets and buyer acknowledgements, then reports the result as counters and gauges. It uses a single `INFRAI_API_KEY` and the same `INFRAI_BASE_URL` for Infrai business metrics and account usage, so the ops chart does not need a second credential or another data source.

The flow is intentionally app-shaped. Send a real order-shaped request to the route, get the handoff state back, then query the two series a dashboard needs.

## Run the handoff route

```bash
npm install
cp .env.example .env
set -a && source .env && set +a
npm run dev
```

In another terminal, submit an order where the assets are ready but the buyer's latest update is still pending:

```bash
curl -s http://localhost:3000/orders/handoff \
  -H 'content-type: application/json' \
  -d '{
    "orderId":"order_1042",
    "sellerId":"seller_7",
    "buyerId":"buyer_12",
    "sellerAssets":[
      {"assetId":"download_1","kind":"download","ready":true},
      {"assetId":"license_1","kind":"license","ready":true}
    ],
    "buyerUpdates":[
      {"updateId":"delivery_notice","acknowledged":true},
      {"updateId":"license_notice","acknowledged":false}
    ]
  }'
```

Expected response:

```json
{"orderId":"order_1042","status":"awaiting_buyer","readyAssetCount":2,"pendingBuyerUpdateCount":1}
```

That decision emits `marketplace.order_handoff` as a counter, plus gauges for ready seller assets and pending buyer updates. The order id and metric name make up the idempotency key for each write, so a retried route call still represents the same handoff observation.

The main gotcha is decision order. Incomplete seller assets beat an unacknowledged buyer update. That keeps the response aimed at the side that can unblock the order first.

## Feed the chart

```bash
npm run chart
```

The script reads `metrics.query` for marketplace handoffs and `account.usage.timeseries` for platform usage. Both requests go through the same Bearer key and base URL. The JSON result returns two labelled series, ready for a Next.js route handler or server component to reshape for whatever chart library you use.

The REST helper unwraps Infrai's `{ ok, data, error, metadata }` envelope before deciding on status handling. A rejected request stays a client response when that fits, and rate limiting follows `Retry-After` or exponential backoff. No SDK layer to configure here.

## Verify the business rule

```bash
npm test
npm run typecheck
```

The focused test submits two ready assets and one unacknowledged buyer update. The expected decision is `awaiting_buyer`, with `readyAssetCount: 2` and `pendingBuyerUpdateCount: 1`. A second case shows that a pending seller instruction keeps the order at `awaiting_seller`.

## Cut over from StatsD or Datadog

1. Keep the current emitter running while this route reports the same handoff decisions to Infrai.
2. Compare counter totals and gauge movement across one representative order window.
3. Point the Next.js chart data loader at `loadMarketplaceUsageChart()` and confirm both labelled series render.
4. Remove the old emitter after the comparison window, and keep its config around for one release.

Rollback is a route-level change: restore the previous emitter and chart data loader, then redeploy. The marketplace decision function is separate from the reporting client, so handoff behavior stays the same either way.

## Scope

This repository models one synchronous handoff and returns chart-ready source data. Persistence, authentication for marketplace callers, and chart rendering belong in the host app.

## License

MIT

## Wiring it up for real: Marketplace Handoff Metrics Metrics Marketplace Typescript M

The code is kept simple on purpose. Before you ship it, set up the following. The notes below apply to Marketplace Handoff Metrics Metrics Marketplace Typescript M.

**Account & key**

**Marketplace Handoff Metrics Metrics Marketplace Typescript M:** The [Infrai console](https://infrai.cc) gives you one key with one bill across capabilities, so you do not need a second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.