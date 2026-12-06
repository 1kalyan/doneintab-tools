# Regular Expression Examples

These self-contained JavaScript `RegExp` examples illustrate everyday parsing and validation patterns along with safe design practices against catastrophic backtracking (ReDoS).

You can test each pattern interactively in the browser using the [DoneInTab RegEx Tester](https://doneintab.com/developer-tools/regex-tester) or in Node.js / browser DevTools.

---

## 1. ISO-8601 Date Extraction (`YYYY-MM-DD`)

- **Pattern:** `\b(\d{4})-(0[1-9]|1[0-2])-(0[1-9]|[12]\d|3[01])\b`
- **Flags:** `g`
- **Sample input:**
  ```text
  Release dates: 2026-03-15, invalid 2026-13-40, and 2026-11-04.
  ```
- **Expected matches:** `2026-03-15` (groups: `2026`, `03`, `15`) and `2026-11-04` (groups: `2026`, `11`, `04`). `2026-13-40` is rejected.

---

## 2. Semantic Version (SemVer) Parsing

- **Pattern:** `^v?(\d+)\.(\d+)\.(\d+)(?:-([0-9A-Za-z.-]+))?(?:\+([0-9A-Za-z.-]+))?$`
- **Flags:** `gm`
- **Sample input:**
  ```text
  v1.4.2
  2.0.0-rc.1+build.42
  1.2
  ```
- **Expected matches:**
  - `v1.4.2` -> major `1`, minor `4`, patch `2`
  - `2.0.0-rc.1+build.42` -> major `2`, minor `0`, patch `0`, prerelease `rc.1`, build `build.42`
  - `1.2` -> does not match (missing patch segment)

---

## 3. Structured Log Line Parsing with Named Capture Groups

- **Pattern:** `^(?<timestamp>\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}Z)\s+(?<level>INFO|WARN|ERROR)\s+\[(?<service>[a-z0-9-]+)\]\s+(?<message>.+)$`
- **Flags:** `gm`
- **Sample input:**
  ```text
  2026-10-12T08:14:22Z INFO [catalog-reader] Loaded 67 entries
  2026-10-12T08:15:01Z WARN [search-indexer] High queue depth: 412
  ```
- **Expected groups:** `timestamp`, `level`, `service`, `message` extracted per log line.

---

## 4. `key=value` Configuration Pairs (Supporting Quoted Values)

- **Pattern:** `([A-Za-z_][A-Za-z0-9_]*)=("[^"]*"|[^\s]+)`
- **Flags:** `g`
- **Sample input:**
  ```text
  env=staging region=us-east-1 label="Primary Cache" retries=3
  ```
- **Expected matches:**
  1. `env` / `staging`
  2. `region` / `us-east-1`
  3. `label` / `"Primary Cache"`
  4. `retries` / `3`

---

## 5. Basic Email Shape Check (Synthetic Data)

- **Pattern:** `[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}`
- **Flags:** `g`
- **Sample input:**
  ```text
  Contact support@example.com or alerts@example.org. Invalid: user@.com
  ```
- **Expected matches:** `support@example.com`, `alerts@example.org`.

> Note: Regex alone cannot verify mailbox existence or full RFC 5322 syntax; treat regex checks as a lightweight format filter rather than authoritative validation.

---

## 6. Avoiding Catastrophic Backtracking (ReDoS)

Nested quantifiers on overlapping character classes can cause exponential runtime on non-matching input:

- **Unsafe pattern:** `^(a+)+$` tested against `"aaaaaaaaaaaaaaaaaaaaaaaaaaaa!"`
- **Safer alternative:** Avoid nested quantifiers (`^a+$`), use negated character classes (`"[^"]*"` instead of `".*?"` where quotes cannot nest), and anchor boundaries cleanly.

DoneInTab's RegEx Tester executes patterns inside an isolated Web Worker with a 2,000 ms timeout and input bounds (100,000 characters max, 1,000-character pattern max) so an accidental backtracking expression will not freeze your browser tab.
