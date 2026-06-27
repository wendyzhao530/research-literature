# Google Scholar Advanced Search

Use this internal guide when the user wants filters like author, journal, year, title-only, exact phrase, or exclusions.

## Parameter Mapping

- keywords: `q`
- author: `as_sauthors`
- journal/source: `as_publication`
- start year: `as_ylo`
- end year: `as_yhi`
- exact phrase: `as_epq`
- any of these words: `as_oq`
- exclude words: `as_eq`
- title only: `as_occt=title`
- anywhere: `as_occt=any`

Always include:

- `hl=en`
- `num=10`

## Workflow

1. Parse the user's intent into Scholar URL parameters.
2. Navigate to `https://scholar.google.com/scholar?{PARAMS}`.
3. Reuse the same extraction logic as `gs-search`.
4. Report both the parameter mapping and the results.

## Requirements

- Show the constructed parameter set in the final answer.
- Keep result count at 10 by default to reduce CAPTCHA risk.
- If the user asks for unsupported filters, say so directly instead of inventing behavior.
