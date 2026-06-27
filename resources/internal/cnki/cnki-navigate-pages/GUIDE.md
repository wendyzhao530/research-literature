# CNKI Pagination And Sorting

Use this internal guide for `next`, `previous`, `page N`, or sort changes such as date, citations, downloads, relevance, and comprehensive order.

## Workflow

1. Stay on the current CNKI results page.
2. Use one async `evaluate_script` call to click the right page or sort control.
3. Wait for the page marker to change.
4. Return the updated total, page info, active sort, and page URL.
5. If the user wants rows again, run `cnki-parse-results`.

## Rules

- Never guess results context if the page marker is missing.
- Stop on visible CAPTCHA.
