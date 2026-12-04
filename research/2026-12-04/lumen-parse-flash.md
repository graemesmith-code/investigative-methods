# Lumen Parse Flash: OCR for public records that are hard to search

Reference added: 2026-12-04. Status: vendor claims reviewed; not independently tested.

[Datalab's December 3 announcement](https://www.datalab.to/blog/introducing-lumen-parse-flash) introduces a document OCR and layout model for the API and playground's `fast` mode. Datalab quotes **US$1 per 1,000 pages with data sharing**; check [current pricing and data-handling terms](https://www.datalab.to/pricing) before budgeting. It reports 93.6 overall on its own [OmniParseBench](https://github.com/datalab-to/omni_parse_bench), which covers 2,937 pages. That's a benchmark score, not a guarantee of correct transcription of a particular cell or page.

## Why it might matter for reporting

A useful fallback for scanned FOI releases, parliamentary annexes, and old government tables whose built-in text layer is missing or scrambled. The interesting claim is repeatability: Datalab reports zero changed outputs in repeated reads of 1,187 pages. That could reduce spurious alerts when comparing successive editions of a report. A consistent OCR mistake is still a mistake, and changing the parser version can make an unchanged document look different.

For a monitoring desk, use native PDF text first when it's reliable. Keep the original file, URL, retrieval date, document hash and physical page number. Store OCR separately with the parser version (if available) and settings. Compare source files before interpreting an OCR diff, and verify any quotable passage, identifier, or number against the original page.

## Small pilot before adoption

Compare native extraction, local OCR (for example OCRmyPDF/Tesseract), and Lumen on the same 30–50 **already-public** pages, including rotated scans, multilingual text and tables spanning pages. Hand-check a fixed set of fields: dates, award IDs, digits and units, column alignment, and footnotes. Run identical pages twice and compare once against a known revised page. Score missed fields, false change alerts, elapsed time, cost and reporter minutes saved. Use hosted processing only for clearly public test documents; keep confidential source material and unpublished records out of the pilot. No account, upload, spend or integration was needed to write this note.
