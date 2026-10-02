# Development

Office Language Doctor is a browser-first TypeScript/Vite application.

## Main architecture

- `src/lib/document/engine.ts`: format router
- `src/lib/language/detect.ts`: advisory detector
- `src/lib/language/smart-fix.ts`: Smart Fix policy
- `src/lib/docx/*`: Word OOXML
- `src/lib/pptx/*`: PowerPoint OOXML
- `src/lib/odf/*`: OpenDocument
- `src/lib/rtf/*`: RTF
- `src/lib/report/audit.ts`: CSV/JSON audit exports

## CI

Project validation runs on the approved Windows self-hosted runner `DESKTOP-0NEP6ON`.

Normal CI covers:

- PowerPoint XML regression;
- language detector;
- Word scan/repair;
- OpenDocument scan/repair;
- format variants and macro-binary preservation;
- Smart Fix policy;
- diagnostic labels;
- report exports;
- RTF scan/repair;
- public landing page;
- production build.

The repository does not execute untrusted pull-request code on the self-hosted runner.

## Deployment

The local runner builds Vite and publishes the generated site to `gh-pages`.

The custom domain is preserved through `public/CNAME`:

**https://language-doctor.cecolab.cat/**

The deployment also publishes `robots.txt`, `sitemap.xml` and the social preview image.

## Version policy

The current package version remains **0.5.0**. Post-release work accumulates under **Unreleased** until a deliberate next release.
