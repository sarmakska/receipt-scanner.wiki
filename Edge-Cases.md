# Edge Cases

Real receipts are messy. Here's what breaks and what to do about it.

## Rotated and skewed photos

The starter calls `sharp().rotate()` which respects EXIF orientation. Phones encode rotation in EXIF, so a "sideways" photo straightens automatically.

What this doesn't fix: skewed photos taken at an angle. The model handles mild skew (up to ~15 degrees) without complaint. Heavy skew (45 degrees) causes accuracy to drop ~10 percentage points.

**Fix**: optionally pre-deskew with `sharp().sharpen().affine()` or use a perspective-correction library like `jscanify`. Usually not worth the dependency.

## Faded thermal paper

Receipts older than ~6 months on thermal paper become unreadable. Vision models still try, often hallucinating numbers.

**Detection**: if the model returns `null` for `total` and `subtotal`, assume the photo is too faded.

**Mitigation**: add a "low confidence" flag in the UI. Don't auto-save these.

```ts
const lowConfidence =
  receipt.total === null ||
  receipt.subtotal === null ||
  (receipt.items.length === 0 && receipt.total !== null)
```

## Multi-currency receipts

A receipt where the vendor charges in EUR but the customer's card was in GBP includes both. Vision models pick the most prominent.

**Heuristic**: trust whichever currency appears next to the `total` field. If the model returns the wrong one, your downstream code should let users override.

## Tip lines added after print

Restaurant receipts where the customer hand-writes the tip and final total. The model:

- Reads printed tip line as `null` or `0`
- May or may not read the hand-written tip

**Fix**: re-prompt asking specifically about the tip:

```ts
"Look at this receipt. The customer added a hand-written tip and final
total in pen. Read those numbers carefully. Return JSON: { tip: number,
final_total: number }"
```

Two-call pattern, only when the first call returns null tip. Roughly 20 percent extra cost.

## Duplicate detection

Users frequently scan the same receipt twice. Hash the image:

```ts
import { createHash } from 'crypto'
const hash = createHash('sha256').update(buf).digest('hex')
const existing = await db.select().from(receipts).where(eq(receipts.image_hash, hash))
if (existing.length > 0) return { duplicate: true, id: existing[0].id }
```

Store `image_hash` next to the receipt. Reject duplicates or flag them.

## Multi-page receipts (long itemised bills)

Some printers continue onto a second receipt. The starter doesn't merge these. Two options:

1. **Stitch images upstream**: combine into one image before upload. Works if pages are consistent height.
2. **Sequential scans + merge**: scan each, sum totals, concatenate items.

Option 2 is more robust. Add a "this is part 2 of N" flag in the UI.

## Currency symbol vs ISO code

The model usually returns ISO codes (`GBP`, `EUR`) but sometimes returns symbols (`£`, `€`). Normalise:

```ts
const SYMBOLS: Record<string, string> = {
  '£': 'GBP', '€': 'EUR', '$': 'USD', '¥': 'JPY', '₹': 'INR',
}
const ccy = SYMBOLS[receipt.currency!] ?? receipt.currency
```

Note `$` is ambiguous. If you can't tell from context (vendor address etc.), default to USD and let the user override.

## Validation of computed totals

Sanity check the model output:

```ts
function validate(r: Receipt): string[] {
  const issues: string[] = []
  if (r.subtotal && r.tax && r.total) {
    const computed = r.subtotal + r.tax + (r.tip ?? 0)
    if (Math.abs(computed - r.total) > 0.02) {
      issues.push(`Subtotal + tax + tip (${computed}) doesn't equal total (${r.total})`)
    }
  }
  if (r.items.length > 0 && r.subtotal) {
    const sum = r.items.reduce((s, i) => s + (i.total ?? 0), 0)
    if (Math.abs(sum - r.subtotal) > 0.02) {
      issues.push(`Item totals (${sum}) don't equal subtotal (${r.subtotal})`)
    }
  }
  return issues
}
```

Show issues in the UI. Don't silently accept.

## Privacy: redacting card numbers

Some receipts print partial card numbers (`****1234`). The starter passes these through. If you don't want them stored:

```ts
function redactCard(s: string | null) {
  if (!s) return s
  return s.replace(/\d{4,}/g, (m) => '*'.repeat(m.length))
}
```

Apply to `payment_method` and `notes` before persisting.

## Receipts in non-Latin scripts

Vision models read Chinese, Japanese, Arabic, Hindi receipts well. Output may include native script in `vendor` and `description` fields. Make sure your DB columns are `text` (not `varchar` with a small limit) and your tables are UTF-8.

## What the starter doesn't handle

- Real-time camera streaming (snap a photo, scan in-browser without upload)
- Server-side image enhancement (auto-deskew, crop to receipt edges)
- OCR confidence scores (vision API doesn't expose them)

Add these as your needs require.
