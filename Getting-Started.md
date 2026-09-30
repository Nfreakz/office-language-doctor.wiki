# Getting started

## 1. Select a document

Open the [app](https://nfreakz.github.io/office-language-doctor/) and select a [supported file](Supported-Formats). Processing takes place on your device. You can try the [sample RTF](https://github.com/Nfreakz/office-language-doctor/blob/main/public/samples/LanguageDoctor_SAMPLE.rtf).

## 2. Review the audit

Compare the fragment text, stored language, detected language, confidence and location. Stored language can come from direct text metadata, paragraph defaults, styles or document defaults.

Use filters and pagination to review long documents. Language detection is advisory; short or ambiguous text may not provide enough evidence.

## 3. Choose repairs

Select individual mismatches or use **Smart Fix**. Smart Fix preselects only high-confidence mismatches outside Catalan/Valencian. Medium-confidence suggestions and Catalan/Valencian variant choices require explicit review. Matching, undetected and low-confidence fragments are not preselected.

Global remapping is available when mixed-language content is not detected. Review the document's actual languages before using it.

## 4. Download the repaired copy

Repair changes selected proofing-language metadata without translating or rewriting the text. Downloads preserve the file extension and MIME type. The original file is not overwritten.

Open the repaired copy in its office application and review the result.

## Audit exports

Download the complete audit locally as CSV or JSON. Reports include fragment text, stored and detected language, confidence, status, repair target, language source and available locations. CSV formula prefixes are neutralized before export.

[Home](Home) · [Privacy and Limitations](Privacy-and-Limitations)
