# DoneInTab Developer Resource Catalog

**Official website:** [https://doneintab.com](https://doneintab.com)

DoneInTab is a suite of 67 browser-based utilities for PDF manipulation, image editing, developer formatting and encoding, spreadsheet/data conversion, financial modeling, health screening calculations, and text processing.

> **Disclosure:** This public repository is maintained by the DoneInTab team as a developer documentation and resource catalog. The DoneInTab web application itself is proprietary; the MIT license in this repository applies only to the documentation, machine-readable catalog data, and educational examples published here.

## Why Browser-Based Processing

Conventional online converters upload your documents, spreadsheets, or images to a remote server for processing. DoneInTab executes file and data operations locally inside your browser tab using standard Web APIs (`Canvas`, `Web Crypto API`, `DOMParser`, `Blob`, `ArrayBuffer`, and Web Workers) together with client-side libraries (`pdf-lib`, `PDF.js`, WebAssembly `QPDF`, `PapaParse`, and OpenXML spreadsheet engines).

During tool execution, document bytes and inputs remain in temporary browser memory on your device rather than being uploaded to a server.

## Repository Purpose

This repository provides:

- A verified, category-organized reference of all **67** currently available tools on [doneintab.com](https://doneintab.com).
- A machine-readable catalog ([`tools.json`](./tools.json)) for developers, scripts, and tool directories.
- Standalone synthetic datasets and reference notes in [`examples/`](./examples/README.md) illustrating common edge cases such as CSV leading-zero preservation, RFC 4180 quoting, nested JSON flattening, line deduplication, and regular expressions.

---

## Table of Contents

- [Tool Catalog (67 Tools)](#tool-catalog-67-tools)
  - [PDF Tools (23)](#pdf-tools-23)
  - [Image Tools (13)](#image-tools-13)
  - [Developer Utilities (9)](#developer-utilities-9)
  - [Data & Spreadsheet Tools (9)](#data--spreadsheet-tools-9)
  - [Finance Calculators (6)](#finance-calculators-6)
  - [Health & Fitness (3)](#health--fitness-3)
  - [Text Utilities (4)](#text-utilities-4)
- [Privacy Architecture & Practical Limitations](#privacy-architecture--practical-limitations)
- [Workflow Examples](#workflow-examples)
- [Machine-Readable Catalog (`tools.json`)](#machine-readable-catalog-toolsjson)
- [Educational Examples](#educational-examples)
- [Feedback & Contributions](#feedback--contributions)
- [License](#license)

---

## Tool Catalog (67 Tools)

All tools below run client-side in modern browsers without requiring an account.

### PDF Tools (23)

Category index: [`/pdf-tools`](https://doneintab.com/pdf-tools)

| Tool | Description | Input Formats | Output Formats |
| --- | --- | --- | --- |
| [Merge PDF](https://doneintab.com/pdf-tools/merge-pdf) | Combine multiple PDF documents into one unified file and reorder pages. | PDF | PDF |
| [Split PDF](https://doneintab.com/pdf-tools/split-pdf) | Split a PDF by custom page ranges or extract separate single-page files. | PDF | PDF, ZIP |
| [Extract PDF Pages](https://doneintab.com/pdf-tools/extract-pdf-pages) | Extract chosen pages from a PDF into a new document or archive. | PDF | PDF, ZIP |
| [Remove PDF Pages](https://doneintab.com/pdf-tools/remove-pdf-pages) | Delete unwanted pages from a PDF document and save the result. | PDF | PDF |
| [Reorder PDF Pages](https://doneintab.com/pdf-tools/reorder-pdf-pages) | Visually rearrange the page sequence of a PDF document. | PDF | PDF |
| [Rotate PDF](https://doneintab.com/pdf-tools/rotate-pdf) | Rotate individual or all PDF pages by 90, 180, or 270 degrees. | PDF | PDF |
| [Add Page Numbers](https://doneintab.com/pdf-tools/add-page-numbers) | Insert customizable page numbering into headers or footers. | PDF | PDF |
| [JPG to PDF](https://doneintab.com/pdf-tools/jpg-to-pdf) | Convert JPEG (and PNG) images into a PDF with custom page sizes and margins. | JPEG, PNG | PDF |
| [PNG to PDF](https://doneintab.com/pdf-tools/png-to-pdf) | Convert PNG images into a PDF document with transparency preservation. | PNG | PDF |
| [PDF to JPG](https://doneintab.com/pdf-tools/pdf-to-jpg) | Render PDF pages into JPEG images for individual or ZIP download. | PDF | JPEG, ZIP |
| [PDF to PNG](https://doneintab.com/pdf-tools/pdf-to-png) | Render PDF pages into lossless PNG images for individual or ZIP download. | PDF | PNG, ZIP |
| [PDF to Text](https://doneintab.com/pdf-tools/pdf-to-text) | Extract embedded raw text layers directly from PDF pages. | PDF | TXT |
| [Watermark PDF](https://doneintab.com/pdf-tools/watermark-pdf) | Apply text or image watermarks with opacity, rotation, and placement controls. | PDF, PNG, JPEG | PDF |
| [Sign PDF](https://doneintab.com/pdf-tools/sign-pdf) | Draw, type, or upload a visual electronic signature onto PDF pages. | PDF, PNG, JPEG | PDF |
| [Crop PDF](https://doneintab.com/pdf-tools/crop-pdf) | Adjust PDF page CropBox viewports to trim margins. | PDF | PDF |
| [Add Text to PDF](https://doneintab.com/pdf-tools/add-text-to-pdf) | Place text overlays with configurable font size, color, and alignment. | PDF | PDF |
| [Add Image to PDF](https://doneintab.com/pdf-tools/add-image-to-pdf) | Embed PNG or JPEG photos, stamps, or logos onto PDF pages. | PDF, PNG, JPEG | PDF |
| [Grayscale PDF](https://doneintab.com/pdf-tools/grayscale-pdf) | Convert color PDF pages to monochrome bitmaps (up to 50 pages per run). | PDF | PDF |
| [Compress PDF](https://doneintab.com/pdf-tools/compress-pdf) | Optimize PDF streams and strip redundant objects via WebAssembly QPDF. | PDF | PDF |
| [PDF Metadata Viewer](https://doneintab.com/pdf-tools/pdf-metadata-viewer) | Inspect Info Dictionary and XMP metadata packets and export reports. | PDF | JSON, TXT |
| [PDF Metadata Remover](https://doneintab.com/pdf-tools/pdf-metadata-remover) | Strip Info Dictionary and XMP metadata tags from PDF files. | PDF | PDF |
| [Flatten PDF](https://doneintab.com/pdf-tools/flatten-pdf) | Flatten interactive AcroForm fields and annotations into static page content. | PDF | PDF |
| [Protect PDF](https://doneintab.com/pdf-tools/protect-pdf) | Encrypt a PDF with a password and permissions using 256-bit AES. | PDF | PDF |

### Image Tools (13)

Category index: [`/image-tools`](https://doneintab.com/image-tools)

| Tool | Description | Input Formats | Output Formats |
| --- | --- | --- | --- |
| [Image Compressor](https://doneintab.com/image-tools/image-compressor) | Compress JPEG, PNG, and WebP images client-side via Canvas. | JPEG, PNG, WebP | JPEG, PNG, WebP |
| [Image Resizer](https://doneintab.com/image-tools/image-resizer) | Scale images to exact pixel dimensions or percentage scales. | JPEG, PNG, WebP | JPEG, PNG, WebP |
| [Image Converter](https://doneintab.com/image-tools/image-converter) | Convert between JPEG, PNG, and WebP with alpha background options. | JPEG, PNG, WebP | JPEG, PNG, WebP |
| [Crop Image](https://doneintab.com/image-tools/crop-image) | Crop images interactively with 1:1, 16:9, and freeform aspect ratios. | JPEG, PNG, WebP | JPEG, PNG, WebP |
| [Rotate Image](https://doneintab.com/image-tools/rotate-image) | Rotate 90/180/270 degrees or flip images horizontally and vertically. | JPEG, PNG, WebP | JPEG, PNG, WebP |
| [EXIF Viewer](https://doneintab.com/image-tools/exif-viewer) | Inspect embedded EXIF/TIFF camera settings, dates, and GPS tags. | JPEG, PNG, WebP, TIFF | Interactive report |
| [EXIF Remover](https://doneintab.com/image-tools/exif-remover) | Strip EXIF, TIFF, and GPS metadata tags before sharing images. | JPEG, PNG, WebP, TIFF | JPEG, PNG, WebP |
| [C2PA & Image Metadata Cleaner](https://doneintab.com/image-tools/c2pa-remover) | Detect and remove embedded C2PA Content Credentials manifests. | JPEG, PNG, WebP | JPEG, PNG, WebP |
| [Social Media Image Kit Maker](https://doneintab.com/image-tools/social-media-image-maker) | Fit and pad images to social platform presets without auto-cropping. | JPEG, PNG, WebP | JPEG, PNG, SVG, ZIP |
| [SVG Optimizer](https://doneintab.com/image-tools/svg-optimizer) | Minify SVG markup, strip redundant XML metadata, and sanitize scripts. | SVG | SVG |
| [Image Grid / Photo Sheet Maker](https://doneintab.com/image-tools/image-grid-maker) | Arrange multiple photos into A4/Letter sheets or custom grid layouts. | JPEG, PNG, WebP | PNG, PDF |
| [Image Color Picker](https://doneintab.com/image-tools/image-color-picker) | Sample pixel colors with a loupe magnifier in HEX, RGB, and HSL. | JPEG, PNG, WebP | HEX, RGB, HSL |
| [SVG to PNG Converter](https://doneintab.com/image-tools/svg-to-png) | Rasterize sanitized SVG files into transparent or scaled PNGs. | SVG | PNG |

### Developer Utilities (9)

Category index: [`/developer-tools`](https://doneintab.com/developer-tools)

| Tool | Description | Input Formats | Output Formats |
| --- | --- | --- | --- |
| [JSON Formatter](https://doneintab.com/developer-tools/json-formatter) | Prettify, minify, validate, and inspect syntax errors in JSON payloads. | JSON | JSON |
| [Base64 Encoder / Decoder](https://doneintab.com/developer-tools/base64) | Encode and decode UTF-8 text or binary files (up to 20 MB) to Base64. | Text, Binary file | Base64, Text, Binary file |
| [Hash Generator](https://doneintab.com/developer-tools/hash-generator) | Compute SHA-256, SHA-384, SHA-512, and SHA-1 digests via Web Crypto API. | Text, Binary file | SHA-256, SHA-384, SHA-512, SHA-1, TXT |
| [URL Encoder / Decoder](https://doneintab.com/developer-tools/url-encoder) | Percent-encode and decode URI components and full URLs. | Text, URL | Text, URL, TXT |
| [HTML Entity Encoder & Decoder](https://doneintab.com/developer-tools/html-entity-encoder) | Convert characters to named/numeric HTML entities and decode back to text. | Text, HTML | Text, HTML, TXT |
| [UUID / GUID Generator](https://doneintab.com/developer-tools/uuid-generator) | Batch generate RFC 9562 v4 UUIDs and validate existing UUID strings. | None, UUID | UUID, TXT, CSV |
| [RegEx Tester](https://doneintab.com/developer-tools/regex-tester) | Evaluate JavaScript regular expressions in a timeout-guarded Web Worker. | Text, RegEx | Interactive matches |
| [CSS Minifier](https://doneintab.com/developer-tools/css-minifier) | Minify or format CSS stylesheets while preserving `calc()` and custom properties. | CSS | CSS |
| [JSON to TypeScript](https://doneintab.com/developer-tools/json-to-typescript) | Infer TypeScript interfaces and type aliases from JSON sample payloads. | JSON, TXT | TypeScript |

### Data & Spreadsheet Tools (9)

Category index: [`/data-tools`](https://doneintab.com/data-tools)

| Tool | Description | Input Formats | Output Formats |
| --- | --- | --- | --- |
| [CSV to Excel](https://doneintab.com/data-tools/csv-to-excel) | Convert comma, semicolon, or tab-delimited CSV to `.xlsx` preserving leading zeros. | CSV, TSV, TXT | XLSX |
| [Excel to CSV](https://doneintab.com/data-tools/excel-to-csv) | Export `.xlsx` sheets to CSV with custom delimiters and UTF-8 BOM support. | XLSX | CSV |
| [CSV Viewer & Cleaner](https://doneintab.com/data-tools/csv-viewer) | Search, paginate, deduplicate, trim whitespace, and remove empty rows/columns. | CSV, TSV, TXT | CSV |
| [CSV to JSON](https://doneintab.com/data-tools/csv-to-json) | Convert CSV records to JSON arrays or objects while keeping leading zeros as strings. | CSV, TSV, TXT | JSON |
| [JSON to CSV](https://doneintab.com/data-tools/json-to-csv) | Flatten JSON object arrays into CSV with field selection and formula escaping. | JSON, TXT | CSV |
| [XML to JSON](https://doneintab.com/data-tools/xml-to-json) | Transform XML documents into JSON with attribute mapping and XXE protection. | XML, TXT | JSON |
| [JSON to Excel](https://doneintab.com/data-tools/json-to-excel) | Export JSON arrays/objects to `.xlsx` workbooks with flattening and formula defense. | JSON, TXT | XLSX |
| [Excel to JSON](https://doneintab.com/data-tools/excel-to-json) | Extract `.xlsx` worksheets to JSON objects or arrays with multi-sheet selection. | XLSX | JSON |
| [YAML to JSON Converter](https://doneintab.com/data-tools/yaml-to-json) | Parse YAML 1.2 documents and Kubernetes manifests into formatted JSON. | YAML, YML | JSON |

### Finance Calculators (6)

Category index: [`/finance-tools`](https://doneintab.com/finance-tools)

| Tool | Description | Input Formats | Output Formats |
| --- | --- | --- | --- |
| [Mortgage Calculator](https://doneintab.com/finance-tools/mortgage-calculator) | Fixed-rate U.S. mortgage calculator covering P&I, taxes, insurance, PMI, HOA, and amortization. | Numeric inputs | Interactive calculation, CSV |
| [Auto Loan Calculator](https://doneintab.com/finance-tools/auto-loan-calculator) | Estimate monthly car payments with sales tax, dealer fees, trade-in credit, and negative equity. | Numeric inputs | Interactive calculation, CSV |
| [Compound Interest Calculator](https://doneintab.com/finance-tools/compound-interest-calculator) | Model compound growth, recurring contributions, and inflation-adjusted balances. | Numeric inputs | Interactive calculation, CSV |
| [Mortgage Refinance Calculator](https://doneintab.com/finance-tools/mortgage-refinance-calculator) | Compare current vs. new mortgage terms, break-even timeline, and lifetime interest. | Numeric inputs | Interactive calculation, CSV |
| [Credit Card Payoff Calculator](https://doneintab.com/finance-tools/credit-card-payoff-calculator) | Model single-card payoffs and compare Debt Snowball vs. Avalanche strategies. | Numeric inputs | Interactive calculation, CSV |
| [FIRE / Retirement Calculator](https://doneintab.com/finance-tools/fire-retirement-calculator) | Estimate years to financial independence using real returns and withdrawal rates. | Numeric inputs | Interactive calculation, CSV |

### Health & Fitness (3)

Category index: [`/health-tools`](https://doneintab.com/health-tools)

| Tool | Description | Input Formats | Output Formats |
| --- | --- | --- | --- |
| [Adult BMI Calculator](https://doneintab.com/health-tools/bmi-calculator) | Calculate Body Mass Index using CDC adult screening categories (U.S. and Metric). | Numeric inputs | Interactive calculation |
| [TDEE / Calorie Needs Calculator](https://doneintab.com/health-tools/tdee-calculator) | Estimate resting energy expenditure (Mifflin-St Jeor) and daily maintenance calories. | Numeric inputs | Interactive calculation |
| [Running Pace Calculator](https://doneintab.com/health-tools/running-pace-calculator) | Compute pace, finish times, and 5K/10K/half-marathon/marathon race splits. | Numeric inputs | Interactive calculation, CSV |

### Text Utilities (4)

Category index: [`/text-tools`](https://doneintab.com/text-tools)

| Tool | Description | Input Formats | Output Formats |
| --- | --- | --- | --- |
| [Text Diff Checker](https://doneintab.com/text-tools/text-diff) | Compare two texts side-by-side or line-by-line with Myers diff and `.diff` export. | Text, TXT, MD, CSV, JSON, DIFF | Interactive diff, DIFF |
| [Word & Character Counter](https://doneintab.com/text-tools/word-counter) | Count words, characters, Unicode graphemes, sentences, paragraphs, and reading time. | Text, TXT, MD, CSV, JSON | Interactive statistics |
| [Case Converter](https://doneintab.com/text-tools/case-converter) | Convert text across 10 case styles including Sentence, Title, camelCase, and snake_case. | Text | Text, TXT |
| [Duplicate Line Remover](https://doneintab.com/text-tools/duplicate-line-remover) | Remove duplicate lines while preserving original order, with trim and sort options. | Text, TXT, CSV, LOG, MD, JSON | Text, TXT |

---

## Privacy Architecture & Practical Limitations

DoneInTab is built around a client-side execution model (detailed on [doneintab.com/about](https://doneintab.com/about) and [doneintab.com/privacy](https://doneintab.com/privacy)):

- **Local memory only:** Files and text inputs are processed inside your browser tab's memory and released when the tab closes or the tool is reset.
- **No server upload for tool execution:** Document bytes, images, spreadsheets, and text inputs are not transmitted to remote servers during tool operation.
- **Standard web hosting & ads disclosure:** As documented in the privacy policy, static web hosts may record standard HTTP access logs (IP address, path, timestamp) for site asset delivery, and third-party advertising networks (with IAB TCF consent management where required) may operate independently of tool inputs.

Practical technical constraints to keep in mind:

- **Device resources:** Processing speed and maximum file sizes depend on your device's CPU and available browser RAM.
- **Encrypted inputs:** Password-protected PDFs and encrypted `.xlsx` workbooks cannot be read or modified without prior decryption.
- **PDF specifics:**
  - `PDF to Text` extracts embedded text layers only and does not run OCR on scanned images.
  - `Sign PDF` places a visual mark and does not apply cryptographic digital certificates.
  - `Grayscale PDF` rasterizes pages (capped at 50 pages per run), flattening searchable text layers and interactive form fields.
  - `Compress PDF` performs lossless object-stream compaction without image downsampling.
  - `Flatten PDF` supports AcroForm fields, not dynamic XFA forms.
- **Canvas & parser bounds:** Image raster operations and PDF-to-image rendering enforce browser canvas caps (`8,192 px` per dimension / `16,777,216` total pixels). Data parsers enforce input/size bounds (e.g., 15 MB XML, 25 MB JSON-to-Excel, 500,000-character YAML, 20 MB Base64 file limit, and a 2,000 ms Web Worker timeout on RegEx evaluation).
- **Spreadsheet safety:** `.xlsx` conversions support Office Open XML (`.xlsx`), not legacy `.xls`. Formulas and macros are not executed; cached values are exported and formula-like prefixes can be escaped to prevent CSV formula injection.

---

## Workflow Examples

### 1. Convert an API JSON response to a typed interface and a safe Excel workbook
1. Validate and inspect structure with [JSON Formatter](https://doneintab.com/developer-tools/json-formatter).
2. Generate TypeScript types with [JSON to TypeScript](https://doneintab.com/developer-tools/json-to-typescript).
3. Flatten nested fields (such as `customer.address.city` in [`examples/json/nested-objects.json`](./examples/json/nested-objects.json)) and export to `.xlsx` with [JSON to Excel](https://doneintab.com/data-tools/json-to-excel).

### 2. Preserve leading zeros when moving CSV records to Excel
Opening [`examples/csv/leading-zeros.csv`](./examples/csv/leading-zeros.csv) directly by double-clicking in Excel strips leading zeros from SKU and ZIP/postal codes (`000412` becomes `412`). Convert it using [CSV to Excel](https://doneintab.com/data-tools/csv-to-excel) or [CSV to JSON](https://doneintab.com/data-tools/csv-to-json) to retain leading-zero identifiers as strings.

### 3. Sanitize documents and images before public sharing
1. Inspect and clear photo EXIF/GPS tags with [EXIF Viewer](https://doneintab.com/image-tools/exif-viewer) and [EXIF Remover](https://doneintab.com/image-tools/exif-remover) (or strip C2PA manifests via [C2PA & Image Metadata Cleaner](https://doneintab.com/image-tools/c2pa-remover)).
2. Inspect and strip PDF author/software tags with [PDF Metadata Viewer](https://doneintab.com/pdf-tools/pdf-metadata-viewer) and [PDF Metadata Remover](https://doneintab.com/pdf-tools/pdf-metadata-remover).
3. Flatten fillable forms with [Flatten PDF](https://doneintab.com/pdf-tools/flatten-pdf) and optionally encrypt with [Protect PDF](https://doneintab.com/pdf-tools/protect-pdf).

### 4. Clean messy text lists and inspect differences
1. Remove duplicate entries from [`examples/text/duplicate-lines.txt`](./examples/text/duplicate-lines.txt) with [Duplicate Line Remover](https://doneintab.com/text-tools/duplicate-line-remover).
2. Verify before/after changes with [Text Diff Checker](https://doneintab.com/text-tools/text-diff).

---

## Machine-Readable Catalog (`tools.json`)

The complete catalog of all 67 tools is maintained in [`tools.json`](./tools.json).

- **Raw URL:** `https://raw.githubusercontent.com/1kalyan/doneintab-tools/main/tools.json`

Top-level fields:
- `catalogVersion`: Semantic version of the catalog structure.
- `lastVerified`: ISO-8601 date (`YYYY-MM-DD`) when the inventory and URLs were verified.
- `site`: Canonical base URL (`https://doneintab.com`).
- `totalTools`: Integer count of cataloged tools (`67`).
- `categories`: Category summary objects (`id`, `name`, `url`, `count`).
- `tools`: Array of tool objects (`id`, `name`, `category`, `description`, `url`, `inputFormats`, `outputFormats`, `processing`, `requiresAccount`, `pricing`, `limitations`).

Example queries:

```bash
# Count tools per category with jq
jq '.tools | group_by(.category) | map({category: .[0].category, count: length})' tools.json

# Find tools that accept PDF input
jq -r '.tools[] | select(.inputFormats | index("PDF")) | "\(.name): \(.url)"' tools.json
```

```js
// Read tools.json in Node.js (v18+)
import fs from "node:fs";

const catalog = JSON.parse(fs.readFileSync("./tools.json", "utf8"));
const dataTools = catalog.tools.filter((t) => t.category === "Data & Spreadsheet");
console.log(dataTools.map((t) => ({ id: t.id, url: t.url })));
```

---

## Educational Examples

The [`examples/`](./examples/README.md) directory contains small, synthetic, self-contained datasets and guides for testing and learning:

- [`examples/csv/leading-zeros.csv`](./examples/csv/leading-zeros.csv) — Preserving string identifiers such as postal codes and SKUs.
- [`examples/csv/quoted-fields.csv`](./examples/csv/quoted-fields.csv) — Handling RFC 4180 commas and escaped quotes.
- [`examples/csv/semicolon-delimited.csv`](./examples/csv/semicolon-delimited.csv) — Delimiter detection and UTF-8 characters in European-style CSVs.
- [`examples/json/nested-objects.json`](./examples/json/nested-objects.json) — Recursive dot-notation flattening and TypeScript type inference.
- [`examples/json/sample-records.json`](./examples/json/sample-records.json) — Clean tabular JSON records for formatting and conversion.
- [`examples/text/duplicate-lines.txt`](./examples/text/duplicate-lines.txt) — Stable deduplication, whitespace trimming, and case sensitivity.
- [`examples/regex/README.md`](./examples/regex/README.md) — Practical JavaScript RegEx patterns, capture groups, and ReDoS avoidance.

---

## Feedback & Contributions

See [`CONTRIBUTING.md`](./CONTRIBUTING.md) for guidelines on:

- Reporting broken links or catalog inaccuracies.
- Suggesting new tools or improvements.
- Contributing original, synthetic educational examples.

For direct inquiries, you can also reach the DoneInTab team via [doneintab.com/contact](https://doneintab.com/contact). Please never share confidential documents, personal data, or credentials in public issues or pull requests.

---

## License

The documentation, `tools.json` catalog data, and educational examples in this repository are licensed under the [MIT License](./LICENSE). This license applies solely to the contents of this public repository and does not grant rights to or open-source the proprietary DoneInTab web application.
