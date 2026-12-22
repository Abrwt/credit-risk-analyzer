# Credit Risk Analyzer

Distribution runs on thin margins and credit, yet most systems show headline sales while hiding which customers are a credit risk and which cost more to serve than they earn. This reads an ordinary invoice ledger and makes both visible: a credit-risk score and expected loss per customer, the true margin after cost-to-serve, and an IFRS 9 provision matrix, all computed live in the browser.

**Live demo → https://abrwt.github.io/credit-risk-analyzer/**

![Dashboard](screenshot.png)

On the sample book: **~₹9.7 cr loss provision, and 21 of 175 customers served at a thin or negative true margin.**

## What it does
- Scores each customer's credit risk (0-100), then estimates default probability and expected loss (PD x EAD x LGD).
- Computes true margin after the full cost to serve each account (transport, handling, packaging, storage, carrying cost).
- Shows KPI tiles, a risk-tier chart, receivables ageing, an IFRS 9 / Ind AS 109 provision matrix, and a clickable risk-by-margin grid that filters a priority table.
- Recomputes live as you move the analysis date, change model assumptions (LGD, cost of capital, provision rates), or upload your own file.

## Use it
Open the **live demo** above, then click **Load sample book** to run it on a representative ~₹500 cr book (synthetic, benchmarked, not a real company). Or upload your own invoice file: one row per invoice, with at least a Customer (ID or name), Invoice Date, and Invoice Amount. Optional columns (payment date, delivery zone, credit terms, gross margin %) sharpen the analysis.

Use the live link, not a downloaded copy. Opening `index.html` straight from disk stops the browser from loading the bundled sample file (a `file://` security restriction), so the sample button fails. To run it locally, serve the folder over HTTP instead, for example:
```bash
python -m http.server
```
then open `http://localhost:8000`.

## How it works
Everything runs client-side in plain HTML, CSS and JavaScript. Spreadsheet parsing uses SheetJS. No data leaves the browser.

## Limits
- The credit-risk score is a transparent **heuristic**, not a model back-tested against real default outcomes. It ranks and flags customers; it does not output probabilities validated on history.
- The sample data is **synthetic**, generated to be realistic rather than drawn from a real company.

## Author
Abhishek Rawat · [GitHub](https://github.com/Abrwt) · [LinkedIn](https://www.linkedin.com/in/abhishek-r37)
