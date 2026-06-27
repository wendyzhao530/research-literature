# Google Scholar Cited By

Use this internal guide when the user wants citation tracking for a known Scholar result.

## Inputs

Accepted forms:

- a `dataCid`
- a paper title, if you first need to resolve the `dataCid` with `gs-search`

## Workflow

1. Resolve the target `dataCid`.
2. Navigate to:
   `https://scholar.google.com/scholar?cites={DATA_CID}&hl=en&num=10`
3. Reuse the `gs-search` extraction script.
4. Present the citing papers with citation counts and their own `dataCid` values.

## Rules

- Prefer direct `dataCid` usage when available.
- If resolving by title, tell the user when the match is ambiguous.
- Mention that `gs-pagination` can continue on cited-by pages too.
