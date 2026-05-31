# Deployment

Three paths. All need the Node runtime because `sharp` requires native bindings.

## Path A: Vercel (recommended for solo)

Easiest. Auto-deploy on push.

1. Import the repo on [vercel.com/new](https://vercel.com/new).
2. Vercel detects Next.js, no config required.
3. Add `ANTHROPIC_API_KEY` in Environment Variables. Add the four `R2_*` variables too if you want image storage.
4. Deploy.

`sharp` is supported on Vercel out of the box; `next.config.mjs` lists it as a server external package so it is not bundled. The scan routes pin the Node runtime.

### Function timeout

`/api/scan` sets `maxDuration = 60` and `/api/scan/batch` sets `maxDuration = 300`. A single scan takes a couple of seconds; the batch route needs the longer budget for large uploads. The 300-second ceiling requires a Vercel plan that allows it; on the free tier, cut the batch size (see [Batch-Upload](Batch-Upload)).

## Path B: Docker

For self-hosted production. `sharp` needs the `vips` system library; the AWS S3 client (for R2) is pure JS and needs nothing extra.

```dockerfile
FROM node:22-alpine AS deps
RUN apk add --no-cache libc6-compat python3 make g++ vips-dev
WORKDIR /app
COPY package*.json pnpm-lock.yaml* ./
RUN corepack enable && pnpm install --frozen-lockfile

FROM node:22-alpine AS builder
RUN apk add --no-cache vips-dev
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN corepack enable && pnpm build

FROM node:22-alpine AS runner
RUN apk add --no-cache vips
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public
EXPOSE 3000
CMD ["node", "server.js"]
```

Add `output: 'standalone'` to `next.config.mjs`, then:

```bash
docker build -t receipt-scanner .
docker run -d -p 3000:3000 \
  -e ANTHROPIC_API_KEY=sk-ant-... \
  -e R2_ACCOUNT_ID=... -e R2_ACCESS_KEY_ID=... \
  -e R2_SECRET_ACCESS_KEY=... -e R2_BUCKET=receipts \
  --restart unless-stopped \
  receipt-scanner
```

The image is around 250MB, fine for Render, Fly.io, and Railway.

## Path C: Render or Railway

Both auto-detect Next.js and offer free tiers.

### Render

1. New -> Web Service -> Connect repo.
2. Environment: Node.
3. Build: `pnpm install && pnpm build`.
4. Start: `pnpm start`.
5. Add `ANTHROPIC_API_KEY` (and the `R2_*` variables).

### Railway

1. New project -> Deploy from GitHub.
2. Set `ANTHROPIC_API_KEY` (and the `R2_*` variables).
3. Done.

## Smoke test

```bash
# 200
curl -I https://your-domain.com

# single scan
curl -F "file=@receipt.jpg" https://your-domain.com/api/scan | jq .

# batch scan
curl -F "file=@a.jpg" -F "file=@b.jpg" https://your-domain.com/api/scan/batch | jq .

# OFX export (post the receipts back)
curl -X POST https://your-domain.com/api/export/ofx \
  -H 'Content-Type: application/json' \
  -d '{"receipts":[{"vendor":"Tesco","date":"2026-05-21","total":5.35,"currency":"GBP","vendor_address":null,"time":null,"items":[],"subtotal":null,"tax":null,"tip":null,"payment_method":null,"notes":null}]}' \
  -o receipts.ofx
```

## Monitoring

Track scan error rate (`ok: false` responses and per-file batch failures), latency (P50/P95/P99), daily token cost, and the Anthropic 429 rate. BetterStack, Axiom, and Sentry all fit.

## Cost

A scan is one vision request plus a small JSON output. Downscaling and the cached system prompt keep it cheap. R2 storage adds a few pennies per thousand receipts and has no egress fee. Measure on your own receipts and tune `MAX_IMAGE_PX` (see [Configuration](Configuration)).
