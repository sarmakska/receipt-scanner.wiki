# Deployment

Three paths.

## Path A: Vercel (recommended for solo)

Easiest. Auto-deploy on push.

1. Fork or import the repo on [vercel.com/new](https://vercel.com/new)
2. Vercel detects Next.js, no config required
3. Add `ANTHROPIC_API_KEY` in Environment Variables
4. Click Deploy

Live in 90 seconds.

`sharp` is supported on Vercel out of the box. `next.config.mjs` already lists it as a `serverExternalPackages` so it doesn't get bundled.

### Function timeout

The starter sets `maxDuration = 60` in `app/api/scan/route.ts`. Vercel's free tier allows this. Pro allows up to 300 seconds.

A scan typically takes 1.5-3 seconds. The 60-second limit is for retries plus headroom.

## Path B: Docker

For self-hosted production.

### Dockerfile

```dockerfile
FROM node:20-alpine AS deps
RUN apk add --no-cache libc6-compat python3 make g++ vips-dev
WORKDIR /app
COPY package*.json pnpm-lock.yaml* ./
RUN corepack enable && pnpm install --frozen-lockfile

FROM node:20-alpine AS builder
RUN apk add --no-cache vips-dev
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN corepack enable && pnpm build

FROM node:20-alpine AS runner
RUN apk add --no-cache vips
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public
EXPOSE 3000
CMD ["node", "server.js"]
```

Add `output: 'standalone'` to `next.config.mjs`.

### Run

```bash
docker build -t receipt-scanner .
docker run -d -p 3000:3000 \
  -e ANTHROPIC_API_KEY=sk-ant-... \
  --restart unless-stopped \
  receipt-scanner
```

### Notes

- `sharp` needs `vips` system library. Alpine ships it as `vips-dev` (build) and `vips` (runtime).
- Image is around 250MB. Acceptable for Render, Fly.io, Railway.

## Path C: Render or Railway

Both auto-detect Next.js and provide free tiers.

### Render

1. New → Web Service → Connect repo
2. Environment: Node
3. Build: `pnpm install && pnpm build`
4. Start: `pnpm start`
5. Add `ANTHROPIC_API_KEY`
6. Free tier sleeps after 15 min idle, wakes in ~30s

### Railway

1. New project → Deploy from GitHub
2. Set `ANTHROPIC_API_KEY`
3. Done

Railway gives $5/month free credits, enough for testing.

## Smoke test

After deploy:

```bash
# Should return 200
curl -I https://your-domain.com

# Scan a receipt
curl -F "file=@receipt.jpg" https://your-domain.com/api/scan | jq .
```

If both work, you're live.

## Monitoring

Track:

- **Scan error rate**: percentage returning `ok: false`
- **Average latency**: P50, P95, P99
- **Cost per day**: tokens × rate. Alert if it doubles unexpectedly.
- **Anthropic 429 rate**: if you start getting rate limited, batch or upgrade.

Tools that work well: [BetterStack Logs](https://betterstack.com/logs), [Axiom](https://axiom.co/), [Sentry](https://sentry.io/) for errors.

## Cost projections

Per 1,000 scans on default settings (Claude 3.5 Sonnet, 1568px max):

| Cost item | Per 1,000 scans |
|---|---|
| Vision API | £13 |
| Vercel function time | £0 (free tier) or £0.10 (Pro) |
| Storage (if persisting images to S3/R2) | £0.05 |
| **Total** | **~£13** |

For a 100-employee company doing 5 receipts/employee/week, that's 26,000/year × £0.013 = **£340/year**. Replaces a typical Expensify subscription that would cost £4-12/user/month.
