# CNKI Paper Detail

Use this internal guide when the user wants the full metadata for one CNKI paper.

## Workflow

1. If a detail URL is provided, navigate to it directly.
2. Wait for the paper detail container.
3. Detect visible CAPTCHA.
4. Extract title, authors, affiliations, abstract, keywords, fund, classification, journal, publication info, and citation-network counts.
5. Return a structured summary.

## Rules

- Strip display suffixes like `网络首发` or `附视频` from titles when needed.
- If JavaScript extraction fails, fall back to snapshot parsing.
