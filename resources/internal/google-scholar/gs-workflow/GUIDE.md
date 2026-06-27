# Google Scholar Workflow

Use this internal guide as the high-level coordinator when the user asks for a complete literature task rather than a single Scholar action.

## Capabilities

- search by keyword
- filtered search
- citation tracing
- full-text resolution
- Zotero export

## Workflow Rules

1. Start by understanding the immediate user outcome: discovery, tracing, reading, or export.
2. Choose the minimum set of lower-level guides needed:
   - `gs-search`
   - `gs-advanced-search`
   - `gs-pagination`
   - `gs-cited-by`
   - `gs-fulltext`
   - `gs-export-zotero`
3. Preserve `dataCid` values throughout the flow.
4. If CAPTCHA appears, stop and ask the user to clear it manually before continuing.
5. Match the user's language in the final response.

## Good Fits

- "Search recent papers on X and give me the most cited ones."
- "Find who cited this paper and export the top three to Zotero."
- "Search a topic, then open the papers that have direct PDFs."
