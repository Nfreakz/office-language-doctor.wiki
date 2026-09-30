# Development

Office Language Doctor is a Vite + TypeScript browser application. Use Node.js 22 and npm.

## Setup

```sh
npm install
npm run dev
```

## Checks and build

```sh
npm run check:xml
npm run check:detector
npm run check:docx
npm run check:odf
npm run check:variants
npm run check:smart-fix
npm run check:diagnostics
npm run check:report
npm run check:rtf
npm run check:public-ui
npm run build
```

Checks cover XML patching, detector calibration, format scanning and repair, macro-binary preservation, Smart Fix, locations and language sources, reports, RTF, public UI and the production build.

## Architecture

| Area | Responsibility |
| --- | --- |
| src/lib/document/ | Shared types, labels and engine routing |
| src/lib/language/ | Local detection and Smart Fix policy |
| src/lib/docx/ | Word OOXML |
| src/lib/pptx/ | PowerPoint OOXML |
| src/lib/odf/ | OpenDocument styles, scanning and repair |
| src/lib/rtf/ | Parser, language mapping and repair |
| src/lib/report/ | Local CSV/JSON exports |
| src/main.ts, src/style.css | UI and styles |

## CI and publication

Validation runs on the project's approved local Windows runner. Untrusted pull-request code is not executed on that machine. GitHub Pages is built by the deployment workflow and published from gh-pages.

## Release policy

The rebuilt repository starts with **0.5.0 Community Edition**, published on 30 September 2026. The v0.5.0 tag pins the release baseline. Later changes accumulate under Unreleased; isolated changes do not automatically increase the package version.

## Remaining validation

Live VBA execution and representative manual OTT/OTP/OTS template checks remain pending. Keep XLSX audit-only work separate from metadata repair. Finer ODS cell coordinates require safe handling of repeated rows/columns and merged cells.

[Home](Home) · [License and Feedback](License-and-Feedback)
