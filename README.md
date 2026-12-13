# Deterministic Python Data Validation & Financial Reconciliation

Read-only local Python pipelines that validate structured documents and financial exports into repeatable, color-coded Excel exception reports. Fixed-scope pilots, async written delivery, zero cloud uploads.

## Live Interactive Demos

All demos run on synthetic data and show real offline validation outputs.

| Tool | What it checks | Live demo | Repository |
|---|---|---|---|
| **PDF Order vs Catalog Validator** | Structured PDF line items against a master SKU catalog (price, pack size, dimensions, unknown SKUs, malformed values) | [Open demo ↗](https://vl-automation.github.io/pdf-catalog-validator/) | [pdf-catalog-validator](https://github.com/vl-automation/pdf-catalog-validator) |
| **Crypto Payout Reconciler** | Payroll/invoice registers against on-chain transfer exports (amount shortfalls, fee deltas, network/token/recipient mismatches, duplicates) | [Open demo ↗](https://vl-automation.github.io/crypto-payout-reconciler/) | [crypto-payout-reconciler](https://github.com/vl-automation/crypto-payout-reconciler) |
| **AP 3-Way Match Validator** | Purchase orders, goods receipts, and supplier invoices before ERP posting (quantity/price variances, over-billing, missing receipts) | [Open demo ↗](https://vl-automation.github.io/ap-3way-match-validator/) | [ap-3way-match-validator](https://github.com/vl-automation/ap-3way-match-validator) |
| **CSV Import Check for Koinly** | Browser-only pre-import validation for Universal CSV files (dates, missing currencies, decimal formats, column counts, duplicates) | [Open demo ↗](https://vl-automation.github.io/csv-import-check/) | [csv-import-check](https://github.com/vl-automation/csv-import-check) |

Also public: [release-monitor](https://github.com/vl-automation/release-monitor) — idempotent GitHub release tracker with SQLite state and Telegram alerts.

## How a pilot works

- **Scope:** One document format or one closed month of transactions, delivered as a standalone Python script + Excel exception workbook.
- **Inputs to start:** Synthetic sample rows or anonymized column headers with one expected output example — no production credentials or wallet keys required.
- **Execution:** Runs locally in read-only mode on your exports; source files and systems are never modified, and no data is uploaded to third-party clouds.
- **Delivery:** Async in writing, fixed scope, verified against agreed acceptance cases.

**Contact:** [fishvl858@gmail.com](mailto:fishvl858@gmail.com?subject=Validation%20pilot%20inquiry)
