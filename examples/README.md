# Educational Examples & Synthetic Datasets

All files in this directory are **100% synthetic, fictional datasets** designed for testing data parsers, experimenting with browser-based conversions, and learning common edge cases in CSV, JSON, plain text, and regular expressions.

No real customer data, personal information, or production credentials appear in any example file.

## Directory Guide

| File | Concept Demonstrated | Applicable DoneInTab Tools |
| --- | --- | --- |
| [`csv/leading-zeros.csv`](./csv/leading-zeros.csv) | Preserving leading zeros in SKUs, postal codes, and account IDs | [CSV to Excel](https://doneintab.com/data-tools/csv-to-excel), [CSV to JSON](https://doneintab.com/data-tools/csv-to-json), [CSV Viewer & Cleaner](https://doneintab.com/data-tools/csv-viewer) |
| [`csv/quoted-fields.csv`](./csv/quoted-fields.csv) | RFC 4180 quoting for embedded commas and escaped double quotes (`""`) | [CSV Viewer & Cleaner](https://doneintab.com/data-tools/csv-viewer), [CSV to JSON](https://doneintab.com/data-tools/csv-to-json), [CSV to Excel](https://doneintab.com/data-tools/csv-to-excel) |
| [`csv/semicolon-delimited.csv`](./csv/semicolon-delimited.csv) | Semicolon-delimited European-style CSVs with UTF-8 accents | [CSV to Excel](https://doneintab.com/data-tools/csv-to-excel), [CSV to JSON](https://doneintab.com/data-tools/csv-to-json), [CSV Viewer & Cleaner](https://doneintab.com/data-tools/csv-viewer) |
| [`json/nested-objects.json`](./json/nested-objects.json) | Recursive dot-notation flattening and TypeScript interface inference | [JSON to CSV](https://doneintab.com/data-tools/json-to-csv), [JSON to Excel](https://doneintab.com/data-tools/json-to-excel), [JSON to TypeScript](https://doneintab.com/developer-tools/json-to-typescript) |
| [`json/sample-records.json`](./json/sample-records.json) | Flat JSON object array for formatting, minifying, and tabular export | [JSON Formatter](https://doneintab.com/developer-tools/json-formatter), [JSON to CSV](https://doneintab.com/data-tools/json-to-csv), [JSON to Excel](https://doneintab.com/data-tools/json-to-excel) |
| [`text/duplicate-lines.txt`](./text/duplicate-lines.txt) | Stable line deduplication, whitespace trimming, and case sensitivity | [Duplicate Line Remover](https://doneintab.com/text-tools/duplicate-line-remover), [Text Diff Checker](https://doneintab.com/text-tools/text-diff), [Word & Character Counter](https://doneintab.com/text-tools/word-counter) |
| [`regex/README.md`](./regex/README.md) | Common RegEx patterns, capture groups, and avoiding ReDoS | [RegEx Tester](https://doneintab.com/developer-tools/regex-tester) |

---

## Standalone Reference Notes

### 1. Why Leading Zeros Disappear in Spreadsheets
Opening a `.csv` file directly in spreadsheet software often triggers automatic numeric parsing: `"000412"` is cast to the integer `412`, and `"02138"` becomes `2138`. In `csv/leading-zeros.csv`, fields like `sku_code`, `postal_code`, and `account_id` are identifiers rather than quantities. Keeping them as text cells during `.xlsx` compilation or keeping them as JSON strings prevents silent data corruption.

Expected JSON output for the first row of `csv/leading-zeros.csv` when parsed with leading-zero string preservation:

```json
{
  "sku_code": "000412",
  "postal_code": "02138",
  "account_id": "00008914",
  "city": "Cambridge",
  "unit_price_usd": "19.50"
}
```

### 2. RFC 4180 Quoting Rules (`csv/quoted-fields.csv`)
Naive CSV splitting with `line.split(",")` breaks whenever a value contains a comma (`"Northgate Supply, Inc."`) or a literal quote mark. Under RFC 4180:
- Fields containing commas, quotes, or line breaks must be wrapped in double quotes (`"..."`).
- A literal double quote inside a quoted field is escaped by doubling it (`""`), e.g. `"12"" Steel Bracket"` represents `12" Steel Bracket`.

### 3. Alternative Delimiters & UTF-8 (`csv/semicolon-delimited.csv`)
In locales where `,` is used as a decimal separator, CSV exports commonly use `;` as the column delimiter. Good CSV tools detect `;`, `\t`, and `|` automatically and support UTF-8 BOM encoding so non-ASCII characters (such as `München` or `Zürich`) render cleanly when opened in spreadsheet applications.

### 4. Flattening Nested JSON (`json/nested-objects.json`)
Tabular formats like CSV and Excel cannot store nested objects natively in a single cell. Recursive dot-notation flattening converts nested paths into columns:

```text
customer.name              -> "Maya Lin"
customer.address.city      -> "Portland"
customer.address.postal    -> "04101"
```

### 5. Stable Deduplication (`text/duplicate-lines.txt`)
When cleaning logs, tags, or lists, **stable** deduplication preserves the order of first appearance instead of sorting alphabetically unless sorting is explicitly requested. Trimming leading/trailing whitespace and toggling case-sensitivity change which lines count as duplicates—making it useful to compare the before/after output in a diff viewer.
