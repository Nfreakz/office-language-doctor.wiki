# Supported formats

**17 formats** are accepted for audit and repair.

| Family | Formats | Representative manual validation |
| --- | --- | --- |
| Word OOXML | DOCX, DOCM, DOTX, DOTM | All four opened correctly after repair in Word; live VBA execution pending |
| PowerPoint OOXML | PPTX, PPTM, POTX, POTM, PPSX, PPSM | All six opened correctly after repair in PowerPoint; live VBA execution pending |
| OpenDocument Text | ODT, OTT | ODT validated in Writer; OTT automated-only |
| OpenDocument Presentation | ODP, OTP | ODP validated in Impress; OTP automated-only |
| OpenDocument Spreadsheet | ODS, OTS | ODS validated in Calc; OTS automated-only |
| Rich Text Format | RTF | Automated checks and representative manual Word validation completed |

## Word

Audit coverage includes the main document, headers, footers, footnotes, endnotes and comments. Effective language is resolved from direct run metadata, character styles, paragraph properties/styles and document defaults. Fragment repair writes a direct language value on the reviewed run.

## PowerPoint

Audit coverage includes slides, notes, charts and SmartArt data. Master/layout placeholder text is excluded from the user-facing audit.

## OpenDocument

ODT, ODP and ODS share one engine. Language metadata is read from text, paragraph and spreadsheet cell styles. ODS fragment repair creates a more specific text/paragraph style, preserving formulas, numeric values and number formats.

ODP rows identify the numbered slide; ODS rows identify the sheet name. CSV/JSON exports use the same locations. Finer ODS cell coordinates are future work.

## RTF

The parser reads character-language metadata and document defaults, nested groups, Unicode escapes and Windows-1252 hex escapes. Embedded objects and complex destinations are excluded from the text audit.

On 30 September 2026, a representative fixture was repaired for Catalan, Basque and Galician, re-scanned with zero likely mismatches and opened in Word without a corruption/repair warning. Expected text and accents were preserved. This is representative validation, not exhaustive compatibility with every RTF producer.

## Macros and templates

Automated checks preserve vbaProject.bin byte-for-byte in representative DOCM and PPTM packages. Manual macro-enabled fixtures contained no live VBA, so live macro execution remains unverified. OTT, OTP and OTS still need representative manual template validation.

## Unsupported formats

Legacy DOC, PPT and XLS binaries are outside the current scope. XLSX is not a proofing-language repair target because SpreadsheetML lacks the equivalent per-text metadata. A future XLSX text-language audit would be a separate feature.

[Home](Home)
