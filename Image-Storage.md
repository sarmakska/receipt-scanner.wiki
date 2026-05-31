# Image Storage

Keep the original receipt images on Cloudflare R2 for an audit trail. Optional: the scanner runs fine without it.

## Why store the original

The structured JSON is what you act on, but auditors and tax offices ask for the original image. Storing it gives you a durable record next to the extracted data, and the content hash doubles as a deduplication key so the same receipt photographed twice does not get stored or counted twice.

## Why R2

Cloudflare R2 is S3-compatible with no egress fees, which suits a workload that writes often and reads rarely (you store every receipt, you fetch one only when someone disputes it). The starter talks to it with the standard AWS S3 client (`@aws-sdk/client-s3`) pointed at the R2 endpoint, so the same code works against S3 or any S3-compatible store if you prefer.

## Configuration

Set all four variables to enable storage:

```
R2_ACCOUNT_ID=your-account-id
R2_ACCESS_KEY_ID=...
R2_SECRET_ACCESS_KEY=...
R2_BUCKET=receipts
```

Create the access key in the Cloudflare dashboard under R2 -> Manage API tokens, scoped to the bucket. The endpoint is derived as `https://<account-id>.r2.cloudflarestorage.com`.

When any of the four is missing, `isStorageConfigured()` returns false and `store()` becomes a no-op: it returns a null key but still computes the SHA-256, so deduplication and audit hashing keep working without an object store.

## How it works

`lib/storage.ts` is the whole integration:

- `sha256(buffer)` content-hashes the original.
- `imageKey(hash, contentType)` builds a content-addressed key like `receipts/<hash>.jpg`. Same bytes, same key.
- `store(buffer, contentType)` writes the object and returns `{ key, sha256 }`.
- `fetch(key)` reads an original back, for an audit or re-scan.

The pipeline calls `store()` before the vision call, so the original (not the downscaled JPEG sent to the model) is what is kept. The returned key and hash flow through `lib/persist.ts` onto the `StoredReceipt` as `image_key` and `image_sha256`.

```ts
const stored = await store(buffer, contentType)   // { key, sha256 }
const { receipt } = await scanReceipt(buffer, contentType)
return save({ receipt, imageKey: stored.key, imageSha256: stored.sha256 })
```

## Deduplication

Because the key is the content hash, re-uploading an identical image overwrites the same object rather than creating a duplicate. The hash is also stored on the receipt row. `docs/schema.sql` puts a unique index on `image_sha256`, so a database insert of a duplicate fails cleanly and you can branch on that to reject or merge.

```sql
create unique index if not exists receipts_image_sha256_idx
  on receipts (image_sha256) where image_sha256 is not null;
```

## Testing

`lib/storage.test.ts` covers the hashing, key building, and the store path with an injected fake S3 client, so the tests assert the upload shape without any network call. `store()` takes an optional client argument for exactly this.

## Security notes

- The R2 credentials are read server-side only and never reach the browser.
- Store originals in a private bucket. If you need to show an image in the UI, generate a short-lived signed URL rather than making the bucket public.
- The starter does not redact card numbers before storing. If you persist images and your receipts print partial card numbers, decide whether that is acceptable for your retention policy.

See [Wire-to-Database](Wire-to-Database) for persisting the `image_key` alongside the rest of the receipt, and [Edge-Cases](Edge-Cases) for redaction.
