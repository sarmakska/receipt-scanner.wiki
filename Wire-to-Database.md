# Wire to Database

The starter ships with a no-op `lib/persist.ts`. Here are the three most common backends to wire it to.

## Option 1: Supabase (recommended for solo / small teams)

Free tier, Postgres, hosted. 90 seconds to wire up.

### Schema

Run in the Supabase SQL editor:

```sql
create table if not exists receipts (
  id uuid primary key default gen_random_uuid(),
  user_id uuid references auth.users(id),
  vendor text,
  vendor_address text,
  date date,
  time time,
  currency text,
  subtotal numeric,
  tax numeric,
  tip numeric,
  total numeric,
  payment_method text,
  notes text,
  raw_image_url text,
  created_at timestamptz default now()
);

create table if not exists receipt_items (
  id uuid primary key default gen_random_uuid(),
  receipt_id uuid references receipts(id) on delete cascade,
  description text not null,
  quantity numeric,
  unit_price numeric,
  total numeric
);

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
import { Receipt } from './schema'

const supabase = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.SUPABASE_SERVICE_ROLE_KEY!,
)

export async function save(receipt: Receipt, userId?: string): Promise<{ id: string }> {
  const { data: r, error } = await supabase
    .from('receipts')
    .insert({
      user_id: userId,
      vendor: receipt.vendor,
      vendor_address: receipt.vendor_address,
      date: receipt.date,
      time: receipt.time,
      currency: receipt.currency,
      subtotal: receipt.subtotal,
      tax: receipt.tax,
      tip: receipt.tip,
      total: receipt.total,
      payment_method: receipt.payment_method,
      notes: receipt.notes,
    })
    .select('id')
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
  return { id: r.id }
}
```

Add to `.env.local`:

```
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SERVICE_ROLE_KEY=eyJ...
```

## Option 2: Postgres directly (no Supabase)

Same schema, swap the client to `pg`:

```ts
import { Pool } from 'pg'
const pool = new Pool({ connectionString: process.env.DATABASE_URL })

export async function save(receipt: Receipt): Promise<{ id: string }> {
  const client = await pool.connect()
  try {
    await client.query('BEGIN')
    const { rows } = await client.query<{ id: string }>(
      `insert into receipts (vendor, date, currency, subtotal, tax, total, payment_method)
       values ($1, $2, $3, $4, $5, $6, $7) returning id`,
      [receipt.vendor, receipt.date, receipt.currency, receipt.subtotal, receipt.tax, receipt.total, receipt.payment_method],
    )
    const id = rows[0].id
    for (const item of receipt.items) {
      await client.query(
        `insert into receipt_items (receipt_id, description, quantity, unit_price, total)
         values ($1, $2, $3, $4, $5)`,
        [id, item.description, item.quantity, item.unit_price, item.total],
      )
    }
    await client.query('COMMIT')
    return { id }
  } catch (e) {
    await client.query('ROLLBACK')
    throw e
  } finally {
    client.release()
  }
}
```

## Option 3: Forward to accounting / automation tool

Often you don't need your own database. Just push the JSON to:

### Xero

```ts
// Use xero-node and create a Receipt object via the API
// https://developer.xero.com/documentation/api/accounting/receipts
```

### QuickBooks Online

```ts
// Use intuit-oauth and the Purchase entity
// https://developer.intuit.com/app/developer/qbo/docs/api/accounting/all-entities/purchase
```

### n8n / Zapier / Make

Just POST the JSON to their incoming webhook URL:

```ts
export async function save(receipt: Receipt) {
  await fetch(process.env.WEBHOOK_URL!, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(receipt),
  })
  return { id: crypto.randomUUID() }
}
```

The webhook tool fans out from there: write to Google Sheets, post to Slack, store in Notion, etc.

## Storing the raw image

The Receipt schema has no image URL because the starter doesn't persist images. Recommended approach:

1. Save image to object storage first (Supabase Storage / S3 / R2)
2. Get the URL
3. Pass to `save()` as `raw_image_url`

```ts
// In app/api/scan/route.ts before calling scanReceipt():
const filename = `receipts/${crypto.randomUUID()}.jpg`
const { data } = await supabase.storage.from('uploads').upload(filename, buf)
// then pass data.path or signed URL to save()
```

This gives you an audit trail. Auditors and tax people love audit trails.
