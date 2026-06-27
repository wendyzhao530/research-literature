# Google Scholar Pagination

Use this internal guide after `gs-search`, `gs-advanced-search`, or `gs-cited-by` when the user asks for next page, previous page, or a specific page number.

## Inputs Required

- `currentUrl` from the last Scholar results page
- intended target: `next`, `previous`, or `page N`

## Workflow

1. Read the `start` query parameter from the current URL.
2. Compute the new offset in increments of 10.
3. Navigate to the updated URL.
4. Reuse the `gs-search` extraction script.
5. Report the new page number and whether more results appear to be available.

## Rules

- Never assume pagination context if no Scholar results URL is available.
- Clamp previous navigation at page 1.
- Preserve all existing query parameters except `start`.
