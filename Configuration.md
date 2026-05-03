# Configuration

Three env vars. One required, two for tuning.

## Required

### `ANTHROPIC_API_KEY`

Anthropic API key with vision access. Standard keys have vision unless you've explicitly limited them.

```
ANTHROPIC_API_KEY=sk-ant-...
```

## Optional

### `VISION_MODEL`

Default: `claude-3-5-sonnet-latest`

Alternatives Anthropic offers:
- `claude-3-5-haiku-latest` — 4x cheaper, ~7 percentage points less accurate
- `claude-3-opus-latest` — pricey, no real accuracy gain over Sonnet for receipts

For comparison with non-Anthropic models, see [Vision Models](Vision-Models).

### `MAX_IMAGE_PX`

Default: `1568`

The longer dimension of the image is resized to this before sending to the API. Smaller = cheaper, faster. Larger = better accuracy on tiny print.

| Value | Cost change | Accuracy change |
|---|---|---|
| 1024 | -30% | -1 to -2 pp |
| 1568 (default) | baseline | baseline |
| 2048 | +35% | +0.5 to +1 pp |
| 4096 | +200% | usually no measurable gain |

1568 is the sweet spot in 2026 because Anthropic's vision tokeniser scales linearly above that.

## Configuration not exposed (hardcoded in `lib/vision.ts`)

These are intentionally hardcoded. Change in code if needed.

### JPEG quality

`jpeg({ quality: 85 })` — visually identical to original on receipts, ~60% smaller.

Higher quality (95+) gives no measurable accuracy gain. Lower (70) starts to matter on small print.

### Auto-rotate

`.rotate()` is on by default. Strips EXIF orientation, applies rotation. Disable only if your input is guaranteed pre-oriented.

### `max_tokens` for the model

Set to 2048. Sufficient for the largest receipt I have ever tested. If you're scanning 50-line restaurant bills with allergens listed, bump to 4096.

### Temperature

Not set, so defaults. For deterministic output, add `temperature: 0` to the API call. Probably what you want for receipts.

## Production hardening (not in starter)

When you put this in front of users, also:

- **Rate limit per user**: 1 scan per second is generous; abuse blocks burn API budget fast. Add `@upstash/ratelimit` or similar.
- **File size cap**: Express default is 1MB. Many phone photos are 5-10MB. Allow up to 10MB but reject above 20MB.
- **MIME type allowlist**: only accept `image/jpeg`, `image/png`, `image/heic`, `image/heif`, `application/pdf` (after rasterisation upstream). Reject everything else.
- **EXIF stripping**: not done by default. `sharp().rotate().withMetadata({})` strips before send. Use this if your users are uploading photos taken outside.
- **Retry on 5xx**: vision API has occasional transient errors. One retry with 500ms backoff catches 80% of them.

All of the above are roughly 100 lines of additions to `app/api/scan/route.ts`.
