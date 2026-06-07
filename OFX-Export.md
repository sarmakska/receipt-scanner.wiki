# OFX Export

Turn scanned receipts into an OFX bank statement that Xero, QuickBooks, GnuCash, and most desktop accounting tools import directly.

## Why OFX

Open Financial Exchange is the lingua franca of personal and small-business finance imports. The starter emits the OFX 1.0.2 SGML dialect rather than OFX 2 XML because the older dialect has the widest importer support. Each scanned receipt becomes one DEBIT transaction (money out) inside a single statement.

## The endpoint

`POST /api/export/ofx` with a JSON body:

```json
{
  "receipts": [ { "vendor": "Tesco", "date": "2026-05-21", "total": 5.35, "currency": "GBP", "...": "..." } ],
  "accountId": "PETTY-CASH",
  "currency": "GBP"
}
```

`accountId` and `currency` are optional. Currency falls back to the first receipt's currency, then GBP. The response is a downloadable `.ofx` file:

```
Content-Type: application/x-ofx; charset=utf-8
Content-Disposition: attachment; filename="receipts.ofx"
```

The UI wires this to the "Export OFX" button: it POSTs the receipts currently on screen and triggers a download.

## What a transaction looks like

```
<STMTTRN>
<TRNTYPE>DEBIT
<DTPOSTED>20260521
<TRNAMT>-5.35
<FITID>2B0F...A1
<NAME>Tesco
<MEMO>Visa ****1234
</STMTTRN>
```

- **TRNAMT** is the receipt total, negated (money out). A receipt with a null total posts as `0.00`.
- **DTPOSTED** is the receipt date as `YYYYMMDD`; if the receipt has no date it falls back to the export date.
- **NAME** is the vendor, truncated to 32 characters, with SGML entities escaped (so `Marks & Spencer` becomes `Marks &amp; Spencer`).
- **MEMO** carries the payment method and notes when present.
- **FITID** is a stable hash of the receipt content. Because it is deterministic, re-exporting the same receipts produces the same ids, so a good importer deduplicates rather than double-counting.

## Statement framing

The export wraps the transactions in a single bank statement with:

- a sign-on response (`SONRS`) and server timestamp
- a `BANKACCTFROM` block using your `accountId`
- `DTSTART` / `DTEND` derived from the earliest and latest posted dates
- a `LEDGERBAL` that sums the debits

## Implementation

`lib/ofx.ts` exports `receiptsToOfx(receipts, options)`. It is pure (no I/O), takes an optional `now` for deterministic output, and is covered by `lib/ofx.test.ts` against a real receipt fixture. Use it directly if you want to generate OFX outside the HTTP route, for example in a scheduled export job.

```ts
import { receiptsToOfx } from '@/lib/ofx'
const ofx = receiptsToOfx(receipts, { accountId: 'PETTY-CASH', currency: 'GBP' })
```

## Importing

- **Xero:** Accounting -> Bank accounts -> Manage account -> Import a statement, choose the `.ofx` file.
- **QuickBooks:** Transactions -> Bank transactions -> Upload from file, select OFX.
- **GnuCash:** File -> Import -> Import OFX/QFX.

Map the imported debits to expense categories in the tool. The starter does not classify expenses; that is the accounting tool's job.

## Caveats

- Receipts without a total post as zero-amount transactions. Fill the total in before exporting if your tool rejects zero amounts.
- The `BANKID` is a placeholder. Some importers require a real routing number; set one in `lib/ofx.ts` if yours does.
- OFX has no line-item concept, so itemised receipt lines are not exported; the transaction carries the total and vendor only. Use the [CSV-Export](CSV-Export) items layout, keep the JSON, or keep the database row if you need the line detail.

See [CSV-Export](CSV-Export) for a spreadsheet export that keeps line-item detail, [Batch-Upload](Batch-Upload) to scan a whole folder before exporting, and [Wire-to-Database](Wire-to-Database) for direct accounting-API integration as an alternative to file import.
