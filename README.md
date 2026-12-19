# Python validation and reconciliation

![Local-only](./local-only.svg) ![Local Browser · No File Uploads](./no-file-uploads.svg)

I build read-only Python checks for orders, invoices and financial exports. The [demo hub](https://vl-automation.github.io/) uses synthetic examples. The CSV checker also works on files you select in your browser.

| Task | Input | Output | Live Demo |
|---|---|---|---|
| [Validate order lines](https://github.com/vl-automation/pdf-catalog-validator) | Structured PDF and SKU catalog | Excel report of price, pack size and dimension differences | [Check an order](https://vl-automation.github.io/pdf-catalog-validator/) |
| [Reconcile payouts](https://github.com/vl-automation/crypto-payout-reconciler) | Payout register and wallet export | Excel summary, matched transfers and exceptions | [Compare transfers](https://vl-automation.github.io/crypto-payout-reconciler/) |
| [Match supplier invoices](https://github.com/vl-automation/ap-3way-match-validator) | Purchase orders, goods receipts and invoices | Excel review queue for duplicates, missing receipts and excess charges | [Review invoices](https://vl-automation.github.io/ap-3way-match-validator/) |
| [Check a CSV for Koinly](https://github.com/vl-automation/csv-import-check) | Universal CSV | In-browser list of header and row errors | [Try the CSV checker](https://vl-automation.github.io/csv-import-check/) |

## Fixed-scope pilots

For one document format or one closed month, send synthetic rows or redacted headers and an example of the expected output. I deliver the script, sample report and instructions in writing over an agreed weekend.

**Contact** [fishvl858@gmail.com](mailto:fishvl858@gmail.com)

Also available · [3 deterministic n8n workflow templates](https://github.com/vl-automation/n8n-templates) (3-way AP match, crypto payout reconciler, supplier catalog validator) · [GitHub release monitor](https://github.com/vl-automation/release-monitor) with SQLite state and Telegram alerts.
