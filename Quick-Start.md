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

`sharp` will compile native bindings for your platform on first install. Takes 20-40 seconds.

## 3. Get an Anthropic key

If you don't have one, [console.anthropic.com](https://console.anthropic.com) gives you free credits on signup, enough to scan a few hundred receipts.

## 4. Configure

```bash
cp .env.example .env.local
```

Edit `.env.local`:

```
ANTHROPIC_API_KEY=sk-ant-...
```

## 5. Run

```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000), pick a receipt photo, click Scan.

## What you should see

1. Upload form
2. After scan: your image preview on the left, structured table on the right
3. "View raw JSON" expander to see the full Zod-validated payload

## If something breaks

| Error | Cause | Fix |
|---|---|---|
| `ANTHROPIC_API_KEY not set` | env not loaded | Restart `pnpm dev` after editing `.env.local` |
| `sharp missing native bindings` | wrong platform | `pnpm rebuild sharp` |
| `Failed to parse JSON` | model returned malformed output | Try a clearer photo, retry once |
| 401 from Anthropic | bad key | Double-check the key, no extra spaces |
| HEIC photos don't work | sharp lacking HEIC support | Convert to JPEG first, or `brew install libheif` and rebuild sharp |

## Try it with

Receipts that scan well:

- Standard till receipts (Tesco, Sainsbury's, Marks & Spencer)
- Restaurant bills with itemised lines
- Hotel folios
- Cab receipts (Uber, Bolt PDFs work after rasterising)

Receipts that fight back:

- Heavily faded thermal paper (older than 6 months)
- Hand-written or stamped receipts
- Receipts with curly edges casting shadows
- Multi-page invoices (this is single-page only)

## Next

- [Vision Models](Vision-Models) — pick a different model
- [Configuration](Configuration) — tune everything
- [Wire to Database](Wire-to-Database) — store the scanned receipts
- [Edge Cases](Edge-Cases) — handle weird photos
