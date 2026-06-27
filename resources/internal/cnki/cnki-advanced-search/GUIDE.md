# CNKI Advanced Search

Use this internal guide when the user needs precise CNKI filtering beyond simple keywords.

## Workflow

1. Navigate to `https://kns.cnki.net/kns/AdvSearch?classid=7NS01R8M`.
2. Parse the user's criteria into field types, query rows, author, journal, years, and source-category checkboxes.
3. Use a single async `evaluate_script` call to fill and submit the old advanced-search form.
4. Return the applied filters, total results, current page, and result URL.
5. Follow with `cnki-parse-results` if the user wants row-level output.

## Rules

- Use the old advanced-search interface because it exposes source-category filters.
- Tell the user exactly which filters were applied.
