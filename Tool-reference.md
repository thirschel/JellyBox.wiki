# Tool reference

Jellybox has **66 tools: 63 browser tools and 3 native PDF tools**. Browser tools process inputs in your tab; native PDF tools upload selected PDFs to this server after fresh consent.

Each page describes supported behavior and limits. Read [shared limits](https://github.com/thirschel/JellyBox/wiki/limits), [file intake requirements](https://github.com/thirschel/JellyBox/wiki/browser-files), and [privacy](https://github.com/thirschel/JellyBox/wiki/privacy) for the common rules.

Text tools, including regex and diff, update after a **300 ms pause** in typing or option changes. Generators also run on open and keep Generate for fresh values. **Settings > Explicit run button** is off by default; turn it on to require a button or Ctrl / Cmd + Enter. Inputs or generation batches over 50,000 UTF-16 code units, file-based tools, native PDF, and recipes remain manual.

## Build-A-Tool

Add supported text transforms to a recipe in the order you want them to run. The picker offers Text Cleanup, Case Converter, YAML/JSON conversion, JSON sorting/formatting/minifying, Base64 and URL component encoding/decoding, and text hashing. For example, run **YAML to JSON**, **Sort JSON keys**, then **Minify JSON** on a YAML document to get compact JSON with sorted keys.

Drag a step by its handle, or use its **Move up** and **Move down** buttons. Press **Escape** or drop outside the list to cancel a drag. Reorder animations respect your reduced-motion setting.

Turn on **Debug** below the tool name before running to see the full text after each step, in order. If a step fails, the trace keeps the completed outputs and marks where the recipe stopped. Turning Debug off clears intermediate outputs without clearing a successful final result.

Select **Save tool** to keep the recipe and reopen it in the editor from **My Tools** on Home. File, image, server PDF, and secret-key operations are not recipe steps. See [recipe limits](https://github.com/thirschel/JellyBox/wiki/limits) and [what is saved](https://github.com/thirschel/JellyBox/wiki/privacy).

## Data

- [JSON](https://github.com/thirschel/JellyBox/wiki/tools-json)
- [JSON key sorter](https://github.com/thirschel/JellyBox/wiki/tools-json-sort)
- [JSON flatten / unflatten](https://github.com/thirschel/JellyBox/wiki/tools-json-flatten)
- [JSON semantic diff](https://github.com/thirschel/JellyBox/wiki/tools-json-diff)
- [JSON tree viewer](https://github.com/thirschel/JellyBox/wiki/tools-json-tree)
- [JSONPath Tester (child-selector subset)](https://github.com/thirschel/JellyBox/wiki/tools-json-path)
- [XML formatter / validator](https://github.com/thirschel/JellyBox/wiki/tools-xml)
- [JSON string escapes](https://github.com/thirschel/JellyBox/wiki/tools-json-string)
- [JSON to CSV](https://github.com/thirschel/JellyBox/wiki/tools-json-csv)
- [Base64](https://github.com/thirschel/JellyBox/wiki/tools-base64)
- [Base32](https://github.com/thirschel/JellyBox/wiki/tools-base32)
- [ROT13](https://github.com/thirschel/JellyBox/wiki/tools-rot13)
- [Morse code](https://github.com/thirschel/JellyBox/wiki/tools-morse)
- [UTF-8 hex](https://github.com/thirschel/JellyBox/wiki/tools-hex)
- [UTF-8 binary](https://github.com/thirschel/JellyBox/wiki/tools-binary)
- [UTF-8 decimal](https://github.com/thirschel/JellyBox/wiki/tools-decimal)
- [UTF-8 octal](https://github.com/thirschel/JellyBox/wiki/tools-octal)
- [URL components](https://github.com/thirschel/JellyBox/wiki/tools-url)
- [URL parser](https://github.com/thirschel/JellyBox/wiki/tools-url-parser)
- [Punycode / IDN inspector](https://github.com/thirschel/JellyBox/wiki/tools-idn)
- [URL tracking cleaner](https://github.com/thirschel/JellyBox/wiki/tools-url-tracking)
- [Query string](https://github.com/thirschel/JellyBox/wiki/tools-query-string)
- [HTML entities](https://github.com/thirschel/JellyBox/wiki/tools-html-entities)
- [Unicode escape converter](https://github.com/thirschel/JellyBox/wiki/tools-unicode-escapes)
- [Unicode code-point inspector](https://github.com/thirschel/JellyBox/wiki/tools-code-points)
- [Unicode normalization](https://github.com/thirschel/JellyBox/wiki/tools-unicode-normalization)
- [SQL IN-clause generator](https://github.com/thirschel/JellyBox/wiki/tools-sql-in)
- [SQL INSERT generator](https://github.com/thirschel/JellyBox/wiki/tools-sql-insert)
- [Regex literal escape](https://github.com/thirschel/JellyBox/wiki/tools-regex-escape)
- [Random strings](https://github.com/thirschel/JellyBox/wiki/tools-random-string)
- [HMAC generator](https://github.com/thirschel/JellyBox/wiki/tools-hmac)
- [Text hashing](https://github.com/thirschel/JellyBox/wiki/tools-hash)
- [JWT decoder](https://github.com/thirschel/JellyBox/wiki/tools-jwt)
- [YAML / JSON](https://github.com/thirschel/JellyBox/wiki/tools-yaml)
- [Number base converter](https://github.com/thirschel/JellyBox/wiki/tools-number-base)
- [ASCII reference](https://github.com/thirschel/JellyBox/wiki/tools-ascii)
- [MIME / HTTP reference](https://github.com/thirschel/JellyBox/wiki/tools-mime-http)
- [SemVer calculator](https://github.com/thirschel/JellyBox/wiki/tools-semver)
- [chmod calculator](https://github.com/thirschel/JellyBox/wiki/tools-chmod)
- [IPv4 / CIDR calculator](https://github.com/thirschel/JellyBox/wiki/tools-ipv4-cidr)
- [CSV workspace](https://github.com/thirschel/JellyBox/wiki/tools-csv)

## Text

- [Text counts](https://github.com/thirschel/JellyBox/wiki/tools-counts)
- [Case conversion](https://github.com/thirschel/JellyBox/wiki/tools-case)
- [Text cleanup](https://github.com/thirschel/JellyBox/wiki/tools-cleanup)
- [Whitespace Visualizer](https://github.com/thirschel/JellyBox/wiki/tools-whitespace-visualizer)
- [Regex tester](https://github.com/thirschel/JellyBox/wiki/tools-regex)
- [Line diff](https://github.com/thirschel/JellyBox/wiki/tools-diff)

## Generators

- [UUID v4 / v7](https://github.com/thirschel/JellyBox/wiki/tools-uuid)
- [Passwords](https://github.com/thirschel/JellyBox/wiki/tools-password)
- [QR generator](https://github.com/thirschel/JellyBox/wiki/tools-qr)

## Converters

- [Unit converter](https://github.com/thirschel/JellyBox/wiki/tools-units)

## Time

- [Timestamps](https://github.com/thirschel/JellyBox/wiki/tools-timestamp)
- [Date Difference](https://github.com/thirschel/JellyBox/wiki/tools-date-difference)

## Files

- [File inspector](https://github.com/thirschel/JellyBox/wiki/tools-file-inspector)
- [File checksum](https://github.com/thirschel/JellyBox/wiki/tools-file-checksum)
- [ZIP creator](https://github.com/thirschel/JellyBox/wiki/tools-zip-create)
- [ZIP extractor](https://github.com/thirschel/JellyBox/wiki/tools-zip-extract)

## Images

- [Contrast Checker](https://github.com/thirschel/JellyBox/wiki/tools-contrast-checker)
- [Image resize](https://github.com/thirschel/JellyBox/wiki/tools-image-resize)
- [Image convert](https://github.com/thirschel/JellyBox/wiki/tools-image-convert)
- [Image compress](https://github.com/thirschel/JellyBox/wiki/tools-image-compress)
- [Image crop](https://github.com/thirschel/JellyBox/wiki/tools-image-crop)
- [Image rotate](https://github.com/thirschel/JellyBox/wiki/tools-image-rotate)

## Native PDF (server)

- [PDF merge](https://github.com/thirschel/JellyBox/wiki/tools-pdf-merge)
- [PDF extract](https://github.com/thirschel/JellyBox/wiki/tools-pdf-extract)
- [PDF reorder](https://github.com/thirschel/JellyBox/wiki/tools-pdf-reorder)

[Documentation](https://github.com/thirschel/JellyBox/wiki/Home)
