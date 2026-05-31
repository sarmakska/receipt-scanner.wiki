# Configuration

One required variable, two for tuning, four optional for storage.

## Required

### `ANTHROPIC_API_KEY`

Anthropic API key with vision access. Standard keys have vision unless explicitly limited.

```
ANTHROPIC_API_KEY=sk-ant-...
```

## Optional: model and image

### `VISION_MODEL`

Default: `claude-opus-4-7`

The vision model the scan call uses. The default is Opus 4.7 for its high-resolution image input and structured-output support. To use a different Anthropic model, set it here; to use a different provider, edit `lib/vision.ts` (see [Vision-Models](Vision-Models)).

### `MAX_IMAGE_PX`

Default: `2576`

The long edge the image is resized to before the vision call. Opus 4.7 reads up to 2576px at full fidelity, so the default matches. Smaller is cheaper and faster; larger does not help past the model's maximum.

| Value | Cost | When |
|---|---|---|
| 1568 | lower | clean, large-print till receipts |
| 2576 (default) | baseline | the Opus 4.7 high-resolution ceiling |
| above 2576 | no gain | the model downsamples back to its max |

## Optional: R2 storage

Set all four to store original images on Cloudflare R2. Leave any unset and storage is a no-op (the scanner still runs). See [Image-Storage](Image-Storage).

```
R2_ACCOUNT_ID=
R2_ACCESS_KEY_ID=
R2_SECRET_ACCESS_KEY=
R2_BUCKET=
```

## Hardcoded in `lib/vision.ts`

These are intentionally in code. Change them there if needed.

### JPEG quality

`jpeg({ quality: 85 })`. Visually identical to the original on receipts and far smaller than PNG. Higher quality buys no measurable accuracy; lower starts to matter on small print.

### Auto-rotate

`.rotate()` is on. It applies EXIF orientation so sideways phone photos straighten before the model sees them.

### `max_tokens`

Set to 4096, enough for a large itemised restaurant bill. Raise it if you scan unusually long receipts.

### System prompt cache

The system prompt carries `cache_control: { type: 'ephemeral' }` so repeat scans within the cache window pay a fraction of the instruction cost. See [Vision-Models](Vision-Models).

## Batch limits

`MAX_FILES` (default 50) and `maxDuration` (default 300s) live in `app/api/scan/batch/route.ts`. The batch worker pool size (default 4) is the second argument to `processBatch` in `lib/pipeline.ts`. See [Batch-Upload](Batch-Upload).

## Production hardening (not in the starter)

When you put this in front of users, also add:

- **Rate limiting per user.** Abuse burns API budget fast. Add `@upstash/ratelimit` or similar.
- **File size cap.** Allow up to ~10MB per image, reject above ~20MB.
- **MIME allowlist.** Accept `image/jpeg`, `image/png`, `image/heic`, `image/heif`, `application/pdf`. Reject the rest.
- **EXIF stripping.** `sharp().rotate().withMetadata({})` strips metadata before send if your users photograph receipts outdoors.
- **Retry on 5xx.** The SDK already retries; add app-level retries if you need more.

Each is roughly a hundred lines on top of the existing routes.
