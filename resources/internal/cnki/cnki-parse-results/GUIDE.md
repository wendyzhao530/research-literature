# CNKI Parse Results

Use this internal guide after `cnki-search`, `cnki-advanced-search`, or `cnki-navigate-pages`.

## Workflow

1. Confirm the current page is a CNKI results page.
2. Detect visible CAPTCHA before parsing.
3. Extract row data from `.result-table-list tbody tr` and `input.cbItem`.
4. Return total count, page info, and row-level fields such as title, authors, journal, date, citations, downloads, `exportId`, and detail URL.

## Rules

- Use `exportId` as the stable export key.
- If DOM extraction fails, fall back to snapshot-based parsing.
