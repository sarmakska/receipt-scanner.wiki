# Architecture

Single-process Next.js app. Two scan routes, one export route, one vision call per scan, one Zod schema enforcing the contract.

## High-level diagram

```mermaid
flowchart TD
    A[Browser: app/page.tsx] -->|one file or many| B{route}
    B -->|single| C[app/api/scan]
    B -->|batch| D[app/api/scan/batch]
    C --> E[lib/pipeline: processReceipt]
    D --> F[lib/pipeline: processBatch]
    F --> E
    E --> G[lib/storage: R2 put + SHA-256]
    E --> H[lib/vision: Opus 4.7 structured output]
    H --> I[lib/schema: Zod validate]
    E --> J[lib/persist: save]
    I --> K[StoredReceipt JSON to UI]
    K --> L[app/api/export/ofx: OFX 1.0.2]
```

## Components

| Component | File | Responsibility |
|---|---|---|
| Single-scan route | `app/api/scan/route.ts` | Accept one upload, run the pipeline, return JSON |
| Batch route | `app/api/scan/batch/route.ts` | Accept many uploads, return per-file results |
| OFX route | `app/api/export/ofx/route.ts` | Turn validated receipts into an OFX statement |
| Pipeline | `lib/pipeline.ts` | The one path: store, scan, persist; batch fan-out |
| Vision client | `lib/vision.ts` | Resize image, call Opus 4.7 with structured output, validate |
| Schema | `lib/schema.ts` | Zod schema, runtime and compile-time types |
| Storage | `lib/storage.ts` | Optional R2 original-image storage |
| OFX | `lib/ofx.ts` | OFX 1.0.2 generation |
| Persistence stub | `lib/persist.ts` | No-op by default, swap with your backend |
| UI | `app/page.tsx` | Upload, tables, OFX export |

## Scan flow

```mermaid
sequenceDiagram
  participant U as Browser
  participant API as /api/scan
  participant S as lib/storage (R2)
  participant Sharp as sharp
  participant V as Opus 4.7
  participant Z as Zod
  participant P as persist

  U->>API: POST FormData(file)
  API->>S: store(buffer) -> { key, sha256 }
  API->>Sharp: rotate + resize 2576px + jpeg q85
  Sharp-->>API: Buffer
  API->>V: messages.create(image, schema, cached system prompt)
  V-->>API: JSON text (constrained to schema)
  API->>Z: parse(JSON)
  Z-->>API: Receipt
  API->>P: save(receipt, key, sha256)
  P-->>API: StoredReceipt
  API-->>U: { ok, id, receipt }
```

## Why each piece

**`sharp` for resize.** Vision APIs charge per token, and image tokens scale with resolution. Downscaling keeps quality high and tokens low. Opus 4.7 reads up to 2576px on the long edge at full fidelity, so the default sits there.

**Auto-rotate.** Phones save photos rotated; without `.rotate()` half the receipts arrive sideways and the model gets confused.

**Structured output.** The model is constrained to the receipt JSON Schema, so it returns valid JSON in the exact shape rather than prose or partial objects. The cached system prompt trims input cost on repeat scans.

**Zod schema as contract.** Even with structured output, I parse the result through Zod. It is a cheap boundary that guarantees the rest of the app only ever sees a validated `Receipt`.

**Content-addressed storage.** The SHA-256 of the original doubles as a deduplication key and an audit hash, and it is computed whether or not R2 is configured.

**Batch fan-out.** `processBatch` runs a small pool of workers over the files so a 50-receipt upload does not serialise into 50 sequential round trips, while keeping the model bill bounded.

## Data shapes

```ts
interface LineItem {
  description: string
  quantity: number | null
  unit_price: number | null
  total: number | null
}

interface Receipt {
  vendor: string | null
  vendor_address: string | null
  date: string | null   // YYYY-MM-DD
  time: string | null   // HH:MM
  currency: string | null
  items: LineItem[]
  subtotal: number | null
  tax: number | null
  tip: number | null
  total: number | null
  payment_method: string | null
  notes: string | null
}

interface StoredReceipt extends Receipt {
  id: string
  image_key: string | null    // R2 object key
  image_sha256: string | null // content hash / dedup key
  scanned_at: string          // ISO timestamp
}
```

Every receipt field is nullable. The model sees what it sees.

## Failure modes

- **Image too dark or blurry:** mostly nulls. Flag low confidence in the UI when most fields are null.
- **Unsupported currency symbol:** the prompt maps common symbols to ISO codes; anything else lands as raw text to normalise.
- **Hand-written receipts:** hit and miss. Printed receipts read well, scribbled tips less so.
- **Vision API rate limit:** returns 429. The SDK retries with backoff.
- **One bad image in a batch:** captured as a per-file error; the rest of the batch still completes.

## Schema-to-schema sync

`lib/schema.ts` holds the Zod contract; `lib/vision.ts` holds a hand-written
`RECEIPT_JSON_SCHEMA` that mirrors it for the structured-output constraint. The
hand-written copy exists only because the SDK's Zod-to-JSON-Schema helper needs
Zod 4 and the project pins Zod 3. Adding a field means editing both. Moving to
Zod 4 collapses the two into one derived schema (tracked as an issue).

## Deployment topology

```mermaid
graph LR
  CDN[Vercel Edge CDN] --> Browser
  Browser --> Func[Vercel Serverless Function]
  Func --> Sharp[sharp on Node runtime]
  Func --> Anth[Anthropic API]
  Func --> R2[Cloudflare R2]
```

Vercel ships `sharp` on the Node runtime, which the scan routes pin. R2 is
reached over HTTPS with the S3 client. No build configuration is needed.
