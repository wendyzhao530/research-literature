# CNKI Export

Use this internal guide when the user wants CNKI records saved to Zotero or emitted as citation data.

## Runtime Requirements

- Zotero desktop is running for Zotero mode
- Python 3 is available
- `shared/scripts/cnki_push_to_zotero.py` is accessible

## Modes

- `zotero`
- `ris`
- `gb`

## Workflow

1. If on a detail page, export the single record from the page's export data.
2. If on a results page, prefer batch export using row `exportId` values.
3. Normalize the export payload into JSON.
4. For Zotero mode, write the JSON to a temporary file and run:

```bash
python3 shared/scripts/cnki_push_to_zotero.py /path/to/generated.json
```

5. For citation-only modes, return the generated citation text directly.

## Rules

- Prefer batch export from results pages when multiple items are requested.
- Preserve Chinese author names as single-field Zotero creators.
