# Privacy and limitations

## Local processing

Document contents, filenames and bytes stay on your device during analysis and repair. The app has no document-upload endpoint, backend database or account system. CSV/JSON reports and repaired downloads are generated locally.

The footer's visit counter makes an external image request to HitsCounter.dev. The application sends no document text, filenames or document bytes with that request. There is no analytics JavaScript SDK or analysis/repair event tracking, and the image uses a no-referrer policy.

## Detection and repair

Language detection is advisory. Short fragments, names, numbers, ambiguous text and mixed-language passages may not support a reliable estimate.

Smart Fix is conservative. Medium-confidence suggestions and Catalan/Valencian variants need explicit review. Global remapping requires careful review of the document's actual language mix.

Repair changes proofing-language metadata; it does not translate or rewrite text. Keep the original and review the downloaded copy in the appropriate office application.

## Current limitations

- Live VBA execution before and after repair remains unverified.
- OTT, OTP and OTS have automated coverage but no representative manual template validation.
- RTF has representative manual Word validation, not exhaustive testing of every RTF producer or embedded-object case.
- XLSX and legacy DOC/PPT/XLS binary formats are not repair targets.
- ODP locations show numbered slides and ODS locations show sheet names; ODS cell coordinates are not provided.

[Supported Formats](Supported-Formats) · [Home](Home)
