# StatementSheet

**PDF statements and receipt photos → clean CSV / XLSX tables, in the browser.**

A single-file web app that reads a bank or card statement PDF — or a photo of a
statement, receipt or invoice — and turns it into an editable table of dates,
descriptions, money in/out and categories you can export to Excel.

- **100% local processing.** PDFs and photos are read inside the browser tab.
  Nothing is uploaded; no account, no sign-up, no server.
- **Works with scans.** Image files (`.jpg`, `.jpeg`, `.png`, `.webp`) and
  image-only (scanned) PDFs are read with Tesseract.js OCR (`kor+eng`), with a
  live progress bar. The OCR engine is fetched from a CDN only when a scan
  needs it — text PDFs never touch the network.
- **No dependencies for the core.** PDF parsing, CSV (UTF-8 BOM) and real
  `.xlsx` (Open XML in a ZIP) writing are hand-written vanilla JavaScript.
- **Bilingual UI** (한국어 / English) with light and dark themes.

## Live site

https://seonwoo8609-hub.github.io/statementsheet/

## What it does

1. **Input** — drop a PDF, a scan, or a photo; or try one of the built-in
   sample statements (a Korean bank statement and a freelance invoice).
2. **Parse** — the PDF parser rebuilds text rows from glyph positions and finds
   the statement header (거래일시 / 적요 / 출금 / 입금 / 잔액, or the English
   equivalents). Scans fall back to OCR: the page image is lifted out of the PDF
   (JPEG or raw/flate bitmap) or taken straight from the uploaded photo, then
   recognised and parsed with the same table logic.
3. **Check** — untick rows you don't need, tap the in/out chip to flip a row,
   pick a category. Totals and the category strip update live.
4. **Export** — `.xlsx` with a `Transactions` sheet plus a `Summary` sheet
   (in/out totals, per-category totals, row count) and a frozen header row, or
   `.csv` with a UTF-8 BOM so Korean text opens correctly in Excel.

Category rules cover income, housing, subscriptions, food, groceries,
transport, shopping, health, travel and transfers.

## Notes

- Password-protected PDFs cannot be parsed in the browser: remove the password
  and upload again.
- A scanned PDF whose page image is stored in an unsupported encoding
  (JPEG 2000, CCITT, JBIG2) cannot be lifted in the browser; export the page as
  an image or screenshot it and upload that instead.
- OCR reads up to three scanned pages at a time; for a longer statement, upload
  the remaining pages as screenshots and they parse into the same table shape.
- The free plan allows two exports; a license key unlocks unlimited use. The
  current build is a demo — no payment is taken, and the test key is shown in
  the upgrade sheet.
- **Launch promo (2026-12-17 ~ 2026-12-19):** `FREE_PROMO_MODE = true` in the
  UI script unlocks unlimited CSV/XLSX exports and swaps the `2 / 2` counter
  for the promo badge. Set it to `false` to restore the two-export limit and
  the upgrade sheet.
- Inside the Pickle mini-app the network is closed, so the OCR engine cannot be
  loaded; image OCR runs in the web version above.

## Files

- `index.html` — the whole app (markup, styles, engine, UI).
- `README.md` — this file.

## Local development

Open `index.html` in any modern browser. There is no build step.

## Tests

`work`-level tests parse the built-in sample PDFs, round-trip a CSV and an XLSX
(ZIP integrity, sheet names, cell values), and exercise the OCR bridge
(recognized lines, recognized word boxes, scanned-PDF image extraction) inside a
QuickJS sandbox. They are not shipped with the site.
