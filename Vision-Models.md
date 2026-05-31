# Vision Models

How the scan call works, why it is built on Claude Opus 4.7 with structured output, and how to point it at a different model.

## The default: Claude Opus 4.7

The starter defaults to `claude-opus-4-7`. Two reasons:

1. **High-resolution vision.** Opus 4.7 reads images up to 2576px on the long edge at full fidelity. That extra resolution is exactly what helps on receipts: small tax-breakdown print, faded thermal lines, and dense itemised restaurant bills. The default `MAX_IMAGE_PX` is set to 2576 to match.
2. **Structured output.** The model is constrained server-side to the receipt JSON Schema, so it returns valid JSON in the exact shape rather than prose I have to strip and repair.

Override the model with the `VISION_MODEL` environment variable.

## How the call is built

`lib/vision.ts` does three things:

1. **Preprocess.** `sharp` auto-rotates, downscales to `MAX_IMAGE_PX`, and re-encodes to JPEG at quality 85.
2. **Call.** `client.beta.messages.create` with the base64 image, a cached system prompt, and `output_format: { type: 'json_schema', schema: RECEIPT_JSON_SCHEMA }` under the `structured-outputs-2025-09-17` beta.
3. **Validate.** The returned JSON text is parsed and run through the Zod schema in `lib/schema.ts`.

```ts
const message = await anthropic.beta.messages.create({
  model: VISION_MODEL,                      // claude-opus-4-7
  max_tokens: 4096,
  betas: ['structured-outputs-2025-09-17'],
  system: [{ type: 'text', text: SYSTEM_PROMPT, cache_control: { type: 'ephemeral' } }],
  messages: [{
    role: 'user',
    content: [
      { type: 'image', source: { type: 'base64', media_type: 'image/jpeg', data: imageBase64 } },
      { type: 'text', text: 'Extract this receipt.' },
    ],
  }],
  output_format: { type: 'json_schema', schema: RECEIPT_JSON_SCHEMA },
})
```

## Prompt caching

The system prompt is identical on every scan, so it carries a `cache_control: { type: 'ephemeral' }` breakpoint. On repeat scans within the cache window the input cost of the system prompt drops to a fraction. The image itself is never cached (it differs every time), so the saving is on the instructions, not the picture.

## Why structured output instead of "JSON only" prompting

The old approach was a system prompt that begged for JSON and a regex to strip markdown fences. Structured output replaces that: the model is constrained to the schema, so malformed JSON, prose preambles, and partial objects do not happen. Zod then re-validates as a cheap boundary. The two layers together mean the rest of the app only ever sees a valid `Receipt`.

## The hand-written JSON Schema

The schema handed to the model lives in `lib/vision.ts` as `RECEIPT_JSON_SCHEMA`, written by hand to mirror `receiptSchema` in `lib/schema.ts`. It is hand-written rather than derived because the SDK's Zod-to-JSON-Schema helper requires Zod 4 and the project pins Zod 3. Keep the two in sync: a field added to one must be added to the other. Moving to Zod 4 (a tracked issue) lets the schema be derived with `betaZodOutputFormat(receiptSchema)` and the hand-written copy deleted.

## Swapping to another provider

`lib/vision.ts` exposes one function, `scanReceipt(buffer, mediaType, client?)`. Replace its body to call a different vision provider, keep returning a `Receipt`, and nothing else in the app changes. The image preprocessing (`preprocessImage`) is reusable as-is. The injectable `client` argument is also how the tests stub the model without any network call.

If you move to a model without native structured output, ask for JSON in the prompt and lean harder on the Zod parse to reject bad output.

## Cost and resolution

Higher input resolution buys accuracy on small print at a higher per-image token cost. The levers:

- `MAX_IMAGE_PX` (default 2576): lower it to cut cost, raise it only if you are losing detail on tiny print.
- JPEG quality is fixed at 85 in `lib/vision.ts`; visually identical to the original on receipts and far smaller than PNG.
- The cached system prompt removes the instruction cost from repeat scans.

Measure on your own receipts before tuning. A clean till receipt needs far less resolution than a dense multi-page restaurant bill.
