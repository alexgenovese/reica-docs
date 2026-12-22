---
name: reica-api
description: "Use when a task needs catalog product photos made by reica from code or an agent: upload products, start generations or batches, review shots and download the approved images through the reica API."
---

# reica API

reica turns a shop's product photos into catalog images. You send product photos and pick a brand profile. reica makes the shots, checks each one, and a person approves it before it can be downloaded.

Base URL: `https://app.getreica.com/api/v1`. The full schema is at `/openapi.json` on the same base.

## Get a key

Open Settings > Developer in reica and create a key. It starts with `reica_live_`. The API is part of the Pro plan as sold, and a pricing contract can include it too. Switch the key off there if it leaks.

Send the key on every call except `/openapi.json`:

```
Authorization: Bearer reica_live_...
```

## Spending credits

Only `POST /generations` and `POST /batches` spend credits. Before you call either one:

1. Call `POST /estimate` with the same body (use `productIds` with one id for a single product).
2. Show the person the `credits`, `balance`, `canAfford`, `skipped` and `alternatives` fields.
3. Start the run only after the person confirms the price.

`POST /estimate` is free and starts nothing. Every run holds its price from the wallet when it starts, and unused credits return when it ends.

## Flow

1. **Upload.** `POST /products/uploads` with `products[]`: `sku`, `photos[]` with `role` (`front`, `back`, `side`, `top`, `detail`, `label`, `extra`), `filename`, `mimeType` and `size`. Each product needs a `front` photo. For each photo, `PUT` the file to its `uploadUrl` with the returned `headers`. The URL is valid for 30 minutes.
2. **Create.** `POST /products` with `products[]`: `productId`, `sku`, `photos[]` (`role`, `storagePath`, `mimeType`, `size`), and optional `name`, `category`, `brandProfileId`. Send `Idempotency-Key`. Read `created` and `failed` in the answer.
3. **Profile.** `GET /brand-profiles` and pick an `id`. Its `shots[].shotKey` values go in `shotKeys` if you want some shots only.
4. **Estimate.** `POST /estimate` with `productIds` and `brandProfileId`. Get the person's yes.
5. **Start.** `POST /generations` (one `productId`) or `POST /batches` (`productIds`, 1 to 200). Send a new `Idempotency-Key`. Save the run `id`.
6. **Poll.** `GET /generations/{id}` or `GET /batches/{id}` every 30 seconds or more, until `status` is `completed`, `completed_with_errors`, `cancelled` or `failed`. Or wait for the `run.completed` webhook.
7. **Review.** `POST /batches/{id}/review` with `{"decision":"approve"}` (optional `shotIds`), or `POST /shots/{id}/review` for one shot. Only approved still lifes can be downloaded.
8. **Download.** `GET /shots/{id}/download` returns the image bytes.

```bash
KEY=reica_live_...
API=https://app.getreica.com/api/v1
curl -H "Authorization: Bearer $KEY" $API/account
curl -X POST -H "Authorization: Bearer $KEY" -H "Content-Type: application/json" \
  -d '{"productIds":["prod_8f2c1a9e4b7d6c30"],"brandProfileId":"bp_1c2d3e4f5a6b7c8d"}' $API/estimate
curl -X POST -H "Authorization: Bearer $KEY" -H "Content-Type: application/json" -H "Idempotency-Key: order-4512" \
  -d '{"productId":"prod_8f2c1a9e4b7d6c30","brandProfileId":"bp_1c2d3e4f5a6b7c8d"}' $API/generations
curl -H "Authorization: Bearer $KEY" $API/generations/run_5d7e9f1a3b2c4d60
curl -X POST -H "Authorization: Bearer $KEY" -H "Content-Type: application/json" \
  -d '{"decision":"approve"}' $API/batches/run_5d7e9f1a3b2c4d60/review
curl -H "Authorization: Bearer $KEY" -o front.png $API/shots/shot_a1b2c3d4e5f60718/download
```

## Idempotency

`POST /products`, `POST /imports`, `POST /generations` and `POST /batches` need an `Idempotency-Key` header (1 to 255 visible ASCII characters). The same key with the same body returns the stored answer with `Idempotent-Replayed: true` and starts nothing. The same key with another body returns `409 IDEMPOTENCY_CONFLICT`. Answers are kept 24 hours. After a `5xx` the key is free, so you can retry with it. After a fixed error, send a new key.

## Errors

Every error body is `{ "error", "code", "details" }`. Test `code`, not `error`.

- `400 INVALID_REQUEST`: `details` lists each `path` and `message`. Fix the body.
- `401`: key missing, wrong or switched off.
- `402 INSUFFICIENT_CREDITS`: the wallet is short. Nothing ran. `details.required` and `details.available` say how much.
- `403`: account blocked, plan without the API, or `BATCH_LIMIT`.
- `404`, `409` (state or idempotency conflict), `413` (storage quota), `422` (`CATEGORY_NOT_SUPPORTED`).
- `429 RATE_LIMITED`: wait `Retry-After` seconds.
- `503`: try again later. Nothing was charged.

## Rate limits

Requests per minute depend on the plan. The limit is per account, across all its keys. `GET /account` returns `requestsPerMinute` and `maxProductsPerBatch`. Each answer carries `X-RateLimit-Limit` and `X-RateLimit-Remaining`. Over the limit you get `429` with `Retry-After`.

## Webhooks

Add an endpoint in Settings > Developer. reica sends `shot.completed`, `shot.failed`, `run.completed` and `import.completed` as a `POST`. Check the `Reica-Signature` header (`t=...,v1=...`): HMAC-SHA256 of `<t>.<raw body>` with the `whsec_` secret. Refuse times older than five minutes.
