# Contributing to DoneInTab Developer Resource Catalog

Thank you for helping keep this public resource accurate and useful.

## Privacy & Security Notice (Read First)

Please **never** include any of the following in public GitHub issues, comments, or pull requests:

- Confidential documents, contracts, medical records, or financial statements
- Personal identifiable information (PII)
- API keys, tokens, passwords, environment variables, or credentials
- Proprietary datasets or source code belonging to third parties

All contributed sample datasets must be **100% original and synthetic**.

---

## How You Can Help

### 1. Report Broken Links
If any URL in [`README.md`](./README.md) or [`tools.json`](./tools.json) returns an error or points to an unexpected destination:
- Open an issue listing the exact URL, where it appears in this repository, and the observed HTTP status or behavior.

### 2. Correct Catalog Inaccuracies
If a tool description, supported input/output format, or documented limitation in `README.md` or `tools.json` does not match the live tool at [doneintab.com](https://doneintab.com):
- Open an issue or submit a pull request specifying the tool `id`, your browser name and version, what is currently documented, and the observed behavior.
- Keep `README.md` and `tools.json` synchronized when submitting corrections.

### 3. Suggest New Tools or Improvements
To suggest a new browser-based utility or an improvement to an existing tool:
- Open an issue describing the use case, expected inputs/outputs, and any client-side constraints (e.g., file size or format compatibility).
- You can also reach the DoneInTab team directly via [doneintab.com/contact](https://doneintab.com/contact).

### 4. Contribute Educational Examples
Pull requests adding small, self-contained educational examples under [`examples/`](./examples/) are welcome when they:
- Use completely fictional, synthetic data.
- Demonstrate a clear data-format, parsing, text, or regex concept useful even outside DoneInTab.
- Include brief documentation in [`examples/README.md`](./examples/README.md) or a local `README.md` explaining expected outputs and applicable tools.

---

## License

This repository's documentation, `tools.json` catalog data, and educational examples are licensed under the [MIT License](./LICENSE). By submitting a contribution to this repository, you agree that your contribution will be licensed under the existing MIT License.

Note: The MIT License covers the published contents of this resource repository only; the DoneInTab web application remains proprietary.
