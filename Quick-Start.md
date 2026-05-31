# Quick Start

Five steps. Roughly 90 seconds.

## 1. Clone

```bash
git clone https://github.com/sarmakska/receipt-scanner.git
cd receipt-scanner
```

## 2. Install

```bash
pnpm install
```

`sharp` compiles native bindings on first install. If your package manager skips its build script, run `pnpm rebuild sharp`.

## 3. Get an Anthropic key

If you do not have one, [console.anthropic.com](https://console.anthropic.com) issues a key. The default model is `claude-opus-4-7`, which needs vision access (standard keys have it).

## 4. Configure

```bash
cp .env.example .env.local
```

Edit `.env.local`:

```
ANTHROPIC_API_KEY=sk-ant-...
```

The `R2_*` variables are optional. Leave them empty to run without object storage; scanning still works end to end.

## 5. Run

```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000), pick one or more receipt photos, click Scan.

## What you should see

1. An upload form that accepts one file or many.
2. After scanning: a structured table per receipt, with item lines, totals, and payment method.
3. A "View raw JSON" expander showing the full validated payload.
4. An "Export OFX" button once at least one receipt is scanned.

## If something breaks

| Error | Cause | Fix |
|---|---|---|
| `ANTHROPIC_API_KEY is not set` | env not loaded | Restart `pnpm dev` after editing `.env.local` |
| `sharp` missing native bindings | wrong platform | `pnpm rebuild sharp` |
| Validation error after a scan | model returned an unexpected shape | Try a clearer photo; if systematic, see [Edge-Cases](Edge-Cases) |
| 401 from Anthropic | bad key | Double-check the key, no extra spaces |
| Images not in R2 | R2 not configured | Set all four `R2_*` variables; see [Image-Storage](Image-Storage) |

## Try it with

Receipts that scan well:

- Standard till receipts (Tesco, Sainsbury's, Marks & Spencer)
- Restaurant bills with itemised lines
- Hotel folios
- Cab receipts

Receipts that fight back:

- Heavily faded thermal paper (older than six months)
- Hand-written or stamped receipts
- Receipts with curly edges casting shadows
- Multi-page invoices (single-page only for now)

## Run the tests

```bash
pnpm test          # vitest, with fixtures, no API calls
pnpm exec tsc --noEmit
pnpm lint
pnpm build
```

## Next

- [Vision-Models](Vision-Models) the model and structured output
- [Batch-Upload](Batch-Upload) scan many at once
- [OFX-Export](OFX-Export) export to accounting tools
- [Image-Storage](Image-Storage) store originals on R2
- [Configuration](Configuration) tune everything
- [Wire-to-Database](Wire-to-Database) store the scanned receipts
