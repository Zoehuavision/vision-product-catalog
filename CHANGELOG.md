# Changelog

## 0.6.5 — 2026-12-28
- Invoice numbers now use the compact format `VCYYYYMMDD###` (for example `VC20261228375`).
- Product matching can find a model inside a line with a category prefix, such as `AVR SX440 5pcs`, while retaining conservative typo suggestions.

## 0.6.4 — 2026-12-28
- Quantity parsing now accepts common suffixes such as `5pcs`, `5 pc`, `5unit`, and `5 pieces`, with spaces or comma/tab separators, plus the existing `× 5` format.

## 0.6.3 — 2026-12-28
- Replaced broad character-overlap suggestions with a strict edit-distance check: exact normalized models match directly, while fuzzy suggestions must be within one character change (two only for long models), capped at five.

## 0.6.2 — 2026-12-28
- Quote descriptions are now blank by default. Added an optional editable description field; only user-entered text is exported to the Excel quote and CSV.

## 0.6.1 — 2026-12-27
- Fixed literal `\\n` characters between template button handlers that stopped the browser from parsing the page script; product matching and template actions now run again.

## 0.6.0 — 2026-12-27
- Added a browser-local USD and CNY template library; save each Excel template once and reuse it automatically by quote currency.
- Added controls to replace saved templates without uploading them to the public repository.


## 0.5.0 — 2026-12-27
- Translated the bulk quote builder interface, guidance, statuses and messages into Simplified Chinese.


## 0.4.1 — 2026-12-27
- Reuse the catalog photo key for product variants that share a product image.


## 0.4.0 — 2026-12-27
- Added imported product models, source remarks, weights, and catalog photos from the supplied workbook; excluded source pricing and stock fields from the public catalog.
- Added product detail and weight display/search, and made duplicate model variants selectable in the quote builder.
- Added automatic invoice numbers in the format VC-YYYY-MM-DD-### and ISO-format invoice dates.
- Removed automatic brand text from the product description written into Excel quotations.

## 0.1.0 — 2026-12-27
- Added a standalone bulk quote draft page.
- Loads product models from the existing catalog data.
- Supports pasted model and quantity lists, exact matching, and manual candidate confirmation.
- Adds editable quantities and prices, total calculation, CSV export, and print-to-PDF.
- Keeps the draft in the browser; no quote data is sent to a server.

## 0.2.0 — 2026-12-27
- Added product photo previews from the catalog and manual photo upload for quote rows.
- Added Excel quotation export with embedded photos and a template-aligned item table.
- Added port, payment terms and delivery time fields, and quote filename generation with date and customer name.
- Excel export requires every quote row to have a photo; matching prices and business terms still require human confirmation.

## 0.3.0 — 2026-12-27
- Added local selection of the user's original USD or CNY Excel template.
- Fill the selected template in the browser while preserving its layout and fixed images; template files are not uploaded or committed to the public repository.
- Added customer address, phone, email and shipping cost inputs.
- Preserve the USD and CNY templates' different product-row counts and totals placement.

## 0.3.1 — 2026-12-27
- Preserve product photo aspect ratios when embedding them in the Excel template.
- Remove original sample product images before adding selected product photos, while retaining the template's fixed images.
- Update the displayed tool version.

## 0.3.2 — 2026-12-27
- Trim excess white or transparent margins from product photos before export.
- Scale photos proportionally to fill more of the template picture cell without stretching.

## 0.3.3 — 2026-12-27
- Removed the conservative 3× enlargement cap so small cropped product photos can fill the template picture cell.
- Continue to preserve each image's aspect ratio within the available cell bounds.
