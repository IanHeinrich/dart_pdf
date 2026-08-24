# Why this fork exists

A fork of [DavBfr/dart_pdf](https://github.com/DavBfr/dart_pdf) carrying one
patch, consumed by [cv-forge](https://github.com/IanHeinrich/cv-forge) as a
`git` dependency on the `printing` package.

## The patch

Branch `printing-5.15.0-pdfjs-baseurl-fix`, branched from the
`printing-5.15.0` tag: one line in `printing/lib/printing_web.dart`.

Reading the `dartPdfJsBaseUrl` JS global — the documented way to point
`PdfPreview`'s web rasterizer at a locally-bundled `pdf.js` instead of the
`unpkg.com` CDN — throws at runtime:

```
TypeError: "...": type 'String' is not a subtype of type 'Never'
```

because the `getProperty(...)` call there is missing its type argument.
Only consumers that actually *set* `dartPdfJsBaseUrl` execute this branch,
which is presumably why it survived release. The fix mirrors the typed call
already used for `dartPdfJsVersion` a few lines below.

Tracked upstream as
[issue #1707](https://github.com/DavBfr/dart_pdf/issues/1707).

## Maintenance

The branch is deliberately one commit away from a release tag, so it stays
trivial to rebase onto a later `printing-x.y.z` tag, and trivial to retire:
once a `printing` release carrying the fix reaches pub.dev, cv-forge drops
its `dependency_overrides` entry and this fork stops mattering.

Nothing here is published to pub.dev. Upstream's Apache-2.0 licence applies
unchanged.
