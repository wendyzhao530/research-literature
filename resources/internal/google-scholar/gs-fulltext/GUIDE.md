# Google Scholar Full Text

Use this internal guide when the user wants to open or compare full-text access options for a Scholar result.

## Preferred Inputs

- a `dataCid` from a prior search result
- or a result number from the current Scholar page when context is clear

## Workflow

1. Work from the current Scholar results page whenever possible.
2. Locate the matching result item and extract:
   - direct full-text link
   - publisher link
   - title
   - author/journal context
3. Derive a DOI link if possible from the publisher URL.
4. Return the links in priority order:
   - direct PDF or HTML
   - DOI
   - publisher page

## Rules

- Do not automatically open links unless the user asks.
- Treat the right-hand Scholar full-text link as the best immediate option.
- If the item is not on the current page, ask the user to search again or navigate back to the page where it appeared.
