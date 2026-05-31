# Edge Cases

Real receipts are messy. Here is what breaks and what to do about it.

## Rotated and skewed photos

`lib/vision.ts` calls `sharp().rotate()`, which applies EXIF orientation, so a sideways phone photo straightens automatically. What this does not fix is perspective skew from shooting at an angle. The model handles mild skew (up to ~15 degrees) without complaint; heavy skew costs accuracy. Pre-deskew with a perspective-correction step upstream if your captures are consistently angled.

## Faded thermal paper

Receipts older than a few months on thermal paper become unreadable. Opus 4.7's high-resolution input helps here more than older models, but past a point the print is simply gone. Detect it: if the model returns `null` for both `total` and `subtotal`, treat the photo as too faded and do not auto-save.

```ts
const lowConfidence =
  receipt.total === null &&
  receipt.subtotal === null
```

## Multi-currency receipts

A receipt charged in EUR but paid on a GBP card shows both. The model picks the most prominent. The system prompt asks for the ISO code next to the total. If it picks the wrong one, let users override downstream.

## Currency symbol vs ISO code

The system prompt instructs the model to map symbols to ISO codes (`£` -> GBP, `€` -> EUR, `$` -> USD, `₹` -> INR). For anything unusual it may pass the symbol through as raw text. Normalise downstream:

```ts
const SYMBOLS: Record<string, string> = { '£': 'GBP', '€': 'EUR', '$': 'USD', '¥': 'JPY', '₹': 'INR' }
const ccy = SYMBOLS[receipt.currency ?? ''] ?? receipt.currency
```

`$` is ambiguous; if you cannot tell from context, default to USD and let the user override.

## Hand-written tips added after print

Restaurant receipts where the customer writes the tip and final total in pen. The model reads the printed tip line and may or may not read the handwriting. If the first scan returns a null tip, re-prompt asking specifically about the hand-written tip and total, and merge. Roughly 20 percent extra cost, only on the receipts that need it.

## Duplicate detection (built in)

Every original is content-addressed by SHA-256 in `lib/storage.ts`, and the hash is stored on the receipt (`image_sha256`). `docs/schema.sql` puts a unique index on it, so an insert of the same image fails cleanly. Catch the conflict and reject or merge rather than double-counting. This is the dedup that used to require hand-rolled hashing; it is now part of the pipeline.

## Validation of computed totals

Structured output and Zod guarantee the shape, not the arithmetic. Sanity-check the numbers if you act on them financially:

```ts
import type { Receipt } from '@/lib/schema'

function checkTotals(r: Receipt): string[] {
  const issues: string[] = []
  if (r.subtotal != null && r.tax != null && r.total != null) {
    const computed = r.subtotal + r.tax + (r.tip ?? 0)
    if (Math.abs(computed - r.total) > 0.02) {
      issues.push(`Subtotal + tax + tip (${computed}) does not equal total (${r.total})`)
    }
  }
  if (r.items.length > 0 && r.subtotal != null) {
    const sum = r.items.reduce((s, i) => s + (i.total ?? 0), 0)
    if (Math.abs(sum - r.subtotal) > 0.02) {
      issues.push(`Item totals (${sum}) do not equal subtotal (${r.subtotal})`)
    }
  }
  return issues
}
```

Surface issues in the UI; do not silently accept.

## Privacy: redacting card numbers

Some receipts print partial card numbers (`****1234`). The starter passes these through and, if R2 is on, stores the original image too. If you must not retain them, redact before persisting:

```ts
function redactCard(s: string | null) {
  return s ? s.replace(/\d{4,}/g, (m) => '*'.repeat(m.length)) : s
}
```

Apply to `payment_method` and `notes`, and decide separately whether to store the original image at all. See [Image-Storage](Image-Storage).

## Receipts in non-Latin scripts

The model reads Chinese, Japanese, Arabic, and Hindi receipts. Output may include native script in `vendor` and `description`. Make sure your database columns are `text` and UTF-8.

## Multi-page receipts

A long bill that continues onto a second receipt is not merged automatically; this is single-page per scan. Either stitch the pages into one image upstream, or scan each and sum the totals yourself. Multi-page PDF support is on the [Roadmap](Roadmap).

## A bad image in a batch

In a batch upload, an unreadable image is reported as a per-file error and the rest of the batch still completes. See [Batch-Upload](Batch-Upload).

## What the starter does not handle

- Real-time camera streaming (scan in-browser without upload)
- Server-side image enhancement (auto-deskew, crop to receipt edges)
- Per-field confidence scores (the vision API does not expose them)

Add these as your needs require.
