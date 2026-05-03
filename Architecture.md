# Architecture

Single-process Next.js app. One API route. One vision API call per scan. One Zod schema enforcing the contract.

## High-level diagram

```mermaid
graph TD
  U[User Browser]
  U -->|POST FormData image| API["/api/scan"]
  API -->|sharp resize+jpeg| RZ[Resized JPEG]
  RZ -->|base64| VAPI[Vision API]
  VAPI -->|JSON text| ZD[Zod validate]
  ZD -->|valid Receipt| PER[lib/persist.save]
  PER -->|id| API
  API -->|JSON receipt + id| U

  classDef ext fill:#a78bfa,stroke:#a78bfa,color:#fff
  class VAPI ext
```

## Components

| Component | File | Responsibility |
|---|---|---|
| API route | `app/api/scan/route.ts` | Accept upload, orchestrate, return JSON |
| Vision client | `lib/vision.ts` | Resize image, call vision API, parse JSON |
| Schema | `lib/schema.ts` | Zod schema, runtime + compile-time types |
| Persistence stub | `lib/persist.ts` | No-op by default, swap with your backend |
| UI | `app/page.tsx` | Upload form, preview, structured table |

## Scan flow

```mermaid
sequenceDiagram
  participant U as Browser
  participant API as /api/scan
  participant Sharp as sharp
  participant V as Vision API
  participant Z as Zod
  participant P as persist

  U->>API: POST FormData(file)
  API->>Sharp: rotate + resize 1568px + jpeg q85
  Sharp-->>API: Buffer
  API->>V: messages.create(image, system prompt)
  V-->>API: text content (JSON)
  API->>Z: parse(JSON)
  Z-->>API: Receipt
  API->>P: save(receipt)
  P-->>API: { id }
  API-->>U: { ok, id, receipt }
```

## Why each piece

**`sharp` for resize.** Vision APIs charge per token, and image tokens scale with resolution. Resizing a 4000x3000 phone photo to 1568px max keeps quality high and tokens low. Roughly 4x cost saving with no measurable accuracy loss on receipts.

**Auto-rotate.** EXIF orientation matters. Phones save photos rotated; if you don't `.rotate()` the image, half your receipts arrive sideways and the model gets confused.

**JPEG re-encode at q85.** PNG and HEIC are larger than they need to be. JPEG at quality 85 is visually identical for receipts and roughly 60 percent smaller.

**Zod schema as contract.** The vision model returns text. Without validation, any malformed JSON crashes downstream. Zod gives you a single place to catch every parse error.

**System prompt with strict format.** "Output JSON only. No backticks, no commentary." This is the difference between a usable system and a pile of regex stripping markdown fences.

**Per-call API, no batching.** Single user, single receipt, single response. Batch processing belongs in a queue + worker, not in a UI route.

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
  date: string | null  // YYYY-MM-DD
  time: string | null  // HH:MM
  currency: string | null
  items: LineItem[]
  subtotal: number | null
  tax: number | null
  tip: number | null
  total: number | null
  payment_method: string | null
  notes: string | null
}
```

Every field nullable. The model sees what it sees. Don't pretend you got more.

## Failure modes

- **Image too dark or blurry**: model returns mostly nulls. Add a "low confidence" hint in the UI when most fields are null.
- **Multi-page PDF**: not supported in this starter. Rasterise to images upstream and scan each page.
- **Unsupported currency symbol**: model puts the symbol in `currency` field as raw text. Normalise downstream.
- **Hand-written receipts**: hit and miss. Vision models read printed receipts well, scribbled tips less well.
- **Vision API rate limit**: returns 429. Add retry with backoff if you serve multiple users concurrently.

## Token cost reference

For a typical phone photo of a UK Tesco receipt at 1568px max:

| Cost element | Tokens | Cost (Claude 3.5 Sonnet) |
|---|---|---|
| Image input | ~1500 | £0.005 |
| System prompt | ~250 | £0.0008 |
| Output JSON | ~500 | £0.0075 |
| **Per scan** | | **~£0.013** |

100 scans/day = roughly £40/month. Acceptable for an internal tool. Painful at consumer volume.

## Deployment topology

```mermaid
graph LR
  CDN[Vercel Edge CDN] --> Browser
  Browser --> Func[Vercel Serverless Function]
  Func --> Sharp[sharp on Linux runtime]
  Func --> Anth[Anthropic API]

  classDef vercel fill:#000,stroke:#fff,color:#fff
  class CDN,Func vercel
```

Vercel ships `sharp` natively. No build configuration needed. Functions need Node runtime (not Edge) because `sharp` requires native bindings.
