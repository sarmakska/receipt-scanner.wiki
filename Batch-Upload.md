# Batch Upload

Scan many receipts in one request. Useful for month-end, where you have a folder of photos rather than one at a time.

## How it works

The UI accepts multiple files. When you select more than one, it posts them all to `/api/scan/batch`; a single file still uses `/api/scan`. The batch endpoint scans every file independently with bounded concurrency and returns a per-file result, so one unreadable image never fails the rest.

```mermaid
flowchart TD
    A[Select N files] --> B[POST many file parts to /api/scan/batch]
    B --> C[processBatch: worker pool]
    C --> D1[processReceipt file 1]
    C --> D2[processReceipt file 2]
    C --> D3[processReceipt file N]
    D1 --> E[per-file ok/error result]
    D2 --> E
    D3 --> E
```

## The endpoint

`POST /api/scan/batch`, multipart form data, one `file` part per receipt. Up to 50 files per request.

Response:

```json
{
  "ok": true,
  "total": 3,
  "succeeded": 2,
  "failed": 1,
  "results": [
    { "filename": "tesco.jpg", "ok": true, "receipt": { "vendor": "Tesco", "total": 5.35, "...": "..." } },
    { "filename": "blurry.jpg", "ok": false, "error": "..." },
    { "filename": "cafe.jpg", "ok": true, "receipt": { "vendor": "Cafe Nero", "...": "..." } }
  ]
}
```

Each `receipt` is a full `StoredReceipt` with an id, the R2 image key (or null), the content hash, and the scan timestamp.

## Concurrency

`processBatch` in `lib/pipeline.ts` runs a pool of workers (default four) over the files. Four parallel vision calls keep a large upload from serialising into one round trip per file, while bounding the model bill and memory. Tune the pool size by passing a second argument to `processBatch` if you call it directly.

```ts
const results = await processBatch(files, 8) // eight at a time
```

## Failure isolation

A file that the model cannot read, or that throws during preprocessing, is captured as `{ ok: false, error }` for that file only. The surrounding files still complete. The UI surfaces the failures in an amber panel listing each filename and its error, and renders tables for the ones that succeeded.

## Limits and hardening

- **File count:** capped at 50 per request in the route. Raise `MAX_FILES` in `app/api/scan/batch/route.ts` if you need more, but mind the function timeout.
- **Function timeout:** the batch route sets `maxDuration = 300`. On Vercel, that needs a plan that allows 300-second functions; the free tier caps lower, so cut the batch size or upgrade.
- **Per-request size:** large batches of full-resolution phone photos can hit body-size limits before they reach the route. For very large jobs, upload in several smaller batches or move to a queue and worker.

## When to reach for a queue instead

The batch endpoint is synchronous: the request stays open until every file is scanned. That is fine for tens of receipts. For hundreds or thousands per run, move the work behind a queue (the pipeline functions are already the unit of work) so the HTTP request returns immediately and a worker drains the queue. That is out of scope for the starter but a small change given the existing `processReceipt` seam.

See [OFX-Export](OFX-Export) to turn a scanned batch into an accounting import, and [Image-Storage](Image-Storage) for the originals.
