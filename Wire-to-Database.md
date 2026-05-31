# Wire to Database

The starter ships with a no-op `lib/persist.ts`. Its `save()` takes the receipt
plus the storage metadata the pipeline gathered and returns a complete
`StoredReceipt`:

```ts
export async function save(input: PersistInput): Promise<StoredReceipt>
// PersistInput = { receipt: Receipt; imageKey: string | null; imageSha256: string | null }
```

Here are the common backends to wire it to. In each, `input.imageKey` is the R2
object key of the original (or null) and `input.imageSha256` is the content hash
that doubles as a deduplication key.

## Option 1: Supabase (recommended for solo / small teams)

Free tier, Postgres, hosted.

### Schema

Run in the Supabase SQL editor (this mirrors `docs/schema.sql`):

```sql
create table if not exists receipts (
  id uuid primary key default gen_random_uuid(),
  user_id uuid references auth.users(id),
  vendor text,
  vendor_address text,
  receipt_date date,
  receipt_time time,
  currency text,
  subtotal numeric(12,2),
  tax numeric(12,2),
  tip numeric(12,2),
  total numeric(12,2),
  payment_method text,
  notes text,
  image_key text,
  image_sha256 text,
  raw jsonb not null,
  created_at timestamptz default now()
);

create table if not exists receipt_items (
  id uuid primary key default gen_random_uuid(),
  receipt_id uuid references receipts(id) on delete cascade,
  description text not null,
  quantity numeric(12,3),
  unit_price numeric(12,2),
  total numeric(12,2)
);

-- Dedup on the original image hash
create unique index if not exists receipts_image_sha256_idx
  on receipts (image_sha256) where image_sha256 is not null;

-- Per-user RLS so users only see their own
alter table receipts enable row level security;
alter table receipt_items enable row level security;
create policy receipts_owner on receipts for all using (user_id = auth.uid());
create policy items_owner on receipt_items for all using (
  receipt_id in (select id from receipts where user_id = auth.uid())
);
```

### `lib/persist.ts`

```ts
import { createClient } from '@supabase/supabase-js'
import { randomUUID } from 'node:crypto'
import type { PersistInput, StoredReceipt } from './schema'

const supabase = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.SUPABASE_SERVICE_ROLE_KEY!,
)

export async function save(input: PersistInput): Promise<StoredReceipt> {
  const { receipt, imageKey, imageSha256 } = input

  const { data: r, error } = await supabase
    .from('receipts')
    .insert({
      vendor: receipt.vendor,
      vendor_address: receipt.vendor_address,
      receipt_date: receipt.date,
      receipt_time: receipt.time,
      currency: receipt.currency,
      subtotal: receipt.subtotal,
      tax: receipt.tax,
      tip: receipt.tip,
      total: receipt.total,
      payment_method: receipt.payment_method,
      notes: receipt.notes,
      image_key: imageKey,
      image_sha256: imageSha256,
      raw: receipt,
    })
    .select('id, created_at')
    .single()
  if (error) throw error

  if (receipt.items.length > 0) {
    await supabase.from('receipt_items').insert(
      receipt.items.map((i) => ({
        receipt_id: r.id,
        description: i.description,
        quantity: i.quantity,
        unit_price: i.unit_price,
        total: i.total,
      })),
    )
  }

  return {
    ...receipt,
    id: r.id,
    image_key: imageKey,
    image_sha256: imageSha256,
    scanned_at: r.created_at ?? new Date().toISOString(),
  }
}
```

Add to `.env.local`:

```
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SERVICE_ROLE_KEY=eyJ...
```

The unique index on `image_sha256` means a re-scan of the same image fails the
insert; catch the conflict and return the existing row instead of inserting a
duplicate.

## Option 2: Postgres directly

Same schema, swap the client to `pg`:

```ts
import { Pool } from 'pg'
import type { PersistInput, StoredReceipt } from './schema'

const pool = new Pool({ connectionString: process.env.DATABASE_URL })

export async function save({ receipt, imageKey, imageSha256 }: PersistInput): Promise<StoredReceipt> {
  const client = await pool.connect()
  try {
    await client.query('BEGIN')
    const { rows } = await client.query<{ id: string; created_at: string }>(
      `insert into receipts
         (vendor, receipt_date, currency, subtotal, tax, total, payment_method, image_key, image_sha256, raw)
       values ($1,$2,$3,$4,$5,$6,$7,$8,$9,$10)
       returning id, created_at`,
      [receipt.vendor, receipt.date, receipt.currency, receipt.subtotal, receipt.tax,
       receipt.total, receipt.payment_method, imageKey, imageSha256, receipt],
    )
    const id = rows[0].id
    for (const item of receipt.items) {
      await client.query(
        `insert into receipt_items (receipt_id, description, quantity, unit_price, total)
         values ($1,$2,$3,$4,$5)`,
        [id, item.description, item.quantity, item.unit_price, item.total],
      )
    }
    await client.query('COMMIT')
    return { ...receipt, id, image_key: imageKey, image_sha256: imageSha256, scanned_at: rows[0].created_at }
  } catch (e) {
    await client.query('ROLLBACK')
    throw e
  } finally {
    client.release()
  }
}
```

## Option 3: Forward to an accounting or automation tool

Often you do not need your own database.

### OFX file import

The simplest path for Xero, QuickBooks, and GnuCash is the built-in OFX export rather than an API integration. See [OFX-Export](OFX-Export).

### Xero / QuickBooks API

```ts
// Xero: xero-node, create a Receipt or BankTransaction
// https://developer.xero.com/documentation/api/accounting/receipts
// QuickBooks: intuit-oauth, the Purchase entity
// https://developer.intuit.com/app/developer/qbo/docs/api/accounting/all-entities/purchase
```

### n8n / Zapier / Make

```ts
import { randomUUID } from 'node:crypto'
import type { PersistInput, StoredReceipt } from './schema'

export async function save({ receipt, imageKey, imageSha256 }: PersistInput): Promise<StoredReceipt> {
  await fetch(process.env.WEBHOOK_URL!, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ receipt, imageKey, imageSha256 }),
  })
  return { ...receipt, id: randomUUID(), image_key: imageKey, image_sha256: imageSha256, scanned_at: new Date().toISOString() }
}
```

The webhook tool fans out from there: Google Sheets, Slack, Notion, and so on.

## Storing the raw image

The pipeline already stores the original on R2 before the scan and passes the
key into `save()` as `imageKey`. Persist it on the row (the schemas above do)
so you keep an audit trail. See [Image-Storage](Image-Storage). If you prefer
Supabase Storage or S3 over R2, swap the client in `lib/storage.ts`; the
interface is the same.
