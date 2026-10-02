# Validation and limits

## Microsoft Office

Representative manual validation exists for DOCX and PPTX repairs in Microsoft Office.

DOCM and PPTM have stronger macro validation:

1. a real macro-enabled file was created;
2. its VBA macro executed successfully before repair;
3. the file was repaired through the public Office Language Doctor web app;
4. the same macro executed successfully again afterward.

Automated regression separately checks that `vbaProject.bin` remains byte-for-byte identical in representative DOCM and PPTM packages.

## OpenDocument

ODT, ODP and ODS were manually validated in LibreOffice Writer, Impress and Calc.

OTT, OTP and OTS passed a real LibreOffice **25.2.3.2** headless engine round-trip on 2026-10-02:

- text reopened correctly after an `en-US → ca-ES` language change;
- OTP retained presentation content;
- OTS preserved `=SUM(B1:B2)` with result `42`.

A visual/manual GUI pass for OTT/OTP/OTS remains optional. Do not describe that optional GUI pass as already completed.

## RTF

A representative repaired RTF opened in Microsoft Word without a corruption/repair warning, preserved text and accents, and rescanned with zero likely mismatches.

## Current boundary

The language detector is advisory. Short or fragmented text can remain low-confidence; Smart Fix deliberately avoids aggressive automatic changes in those cases.
