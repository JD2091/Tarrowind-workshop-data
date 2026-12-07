# Tarrowind Spice Works: workshop data pack

Synthetic data for the UiPath agentic automation workshop (15–16 December 2026).
Tarrowind Spice Works, its suppliers, people, products and every value in this pack are fictional.
Spec limits and results are illustrative, not regulatory references.

## What's inside

| Folder or file | Contents | Used in |
| --- | --- | --- |
| `tarrowind_master_data.xlsx` | Sheets (and Excel tables) **Suppliers** and **LotRegister**, plus a ReadMe sheet | Labs 3, 4, 6, 7; Delegate |
| `TSW-SPEC-BP-001.pdf` | Black pepper specification, version 4 | Lab 2 (optional agent context) |
| `coa-pdf/` | Six supplier Certificates of Analysis, three different supplier layouts | Labs 3, 7 (upload fallback) |
| `coa-text/` | The same six CoAs as plain text | Lab 2 (paste into coaText), Lab 5 (evaluation set) |
| `emails/` | The same six CoAs as supplier emails (.eml) with the PDF attached | Labs 3, 4, 7 |
| `capstone/` | Paprika spec TSW-SPEC-PA-001 and four paprika CoAs (PDF and text) | Capstone |
| `delegate/` | Spec versions 3 and 4, sample QA meeting notes | Delegate use cases 6 and 7 |
| `MANIFEST.csv` | Every file, the lab that uses it, and the branch it triggers | Reference |

## The six test CoAs

| CoA | Lot | Supplier | What's in it | Expected path |
| --- | --- | --- | --- | --- |
| 01 | BP-2612-0101 | SUP-1001 Velarra Agro Exports | All values in spec | Pass, released |
| 02 | BP-2612-0102 | SUP-1002 Sundhara Spice Traders | All values in spec, different layout | Pass, released |
| 03 | BP-2612-0103 | SUP-1003 Kestrel Hill Farms | Moisture 11.8 % (within 5 % of the 12.0 limit) | Review, QA approves, released by QA |
| 04 | BP-2612-0104 | SUP-1002 Sundhara Spice Traders | Allergen cross-contact declaration missing | Review, QA rejects, NCR case |
| 05 | BP-2612-0105 | SUP-1001 Velarra Agro Exports | Salmonella detected in 25 g | Fail, NCR case |
| 06 | BP-2612-0106 | SUP-1003 Kestrel Hill Farms | Aflatoxin B1 7.4 µg/kg (limit 5.0) | Fail, NCR case |

## Getting set up

1. Unzip the pack somewhere you can find it.
2. Upload `tarrowind_master_data.xlsx` to your Google Drive in a folder named `Tarrowind-<your tag>`, for example `Tarrowind-P03`. Open it there and select **File → Save as Google Sheets**. Keep the sheet and column names as they are. To open the file on the VM itself, use LibreOffice Calc.
3. To send a test email: in Gmail, write a new message to your own address, attach the matching PDF from `coa-pdf/`, and use the subject `[TAG] CoA <lot> / <supplier>` with your tag, for example `[P03] CoA BP-2612-0101 / SUP-1001`. The Flow only starts for subjects that begin with your tag.
4. If your Gmail account won't connect, use the PDFs in `coa-pdf/` with the Manual Trigger fallback in Lab 3.

To test the not-approved supplier path, change the supplier ID in a subject to `SUP-1004` (Suspended).
