# Office Language Doctor

**Office Language Doctor 0.5.0 Community Edition** is a NeoRS open-source browser tool for auditing and repairing wrong proofing-language metadata in Microsoft Office, OpenDocument and RTF files.

[Open the public app](https://language-doctor.cecolab.cat/) · [Source code](https://github.com/Nfreakz/office-language-doctor) · [Report an issue](https://github.com/Nfreakz/office-language-doctor/issues)

## Current state

- Public URL: **https://language-doctor.cecolab.cat/**
- Version: **0.5.0 Community Edition**
- License: **MPL-2.0**
- Repairable formats: **17**
- Processing: **local in the browser**
- Backend / account / document upload: **none**

## Highlights

- audits stored proofing-language metadata;
- conservative Smart Fix with explicit Catalan / Valencian choice;
- context-aware Word detection can recover short or ambiguous runs from reliable same-paragraph text;
- contextual Word suggestions are visibly marked and always require review;
- local CSV and JSON audit reports;
- exact ODP slide and ODS sheet + cell/range locations;
- repaired downloads preserve supported extensions and MIME types;
- DOCM and PPTM real VBA execution validated before and after public-web repair;
- OpenDocument template variants validated with a real LibreOffice 25.2.3.2 engine round-trip.

![Office Language Doctor](https://language-doctor.cecolab.cat/social-preview.jpg)
