# CNKI Search

Use this internal guide for paper discovery on CNKI.

## Workflow

1. Navigate to `https://kns.cnki.net/kns8s/search`.
2. Use one async `evaluate_script` call to wait for the input, submit the query, wait for results, detect CAPTCHA, and extract current-page rows.
3. Return a numbered list with title, authors, journal, date, citations, downloads, `exportId`, and detail URL.

## Rules

- If visible Tencent slider CAPTCHA appears, stop and ask the user to solve it manually.
- Preserve `exportId` because it is the key for batch export.
- Prefer direct navigation to paper URLs instead of clicking links that open new tabs.
