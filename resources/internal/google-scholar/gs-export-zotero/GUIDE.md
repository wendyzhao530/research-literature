# Google Scholar Export To Zotero

Use this internal guide when the user wants to push Scholar results into Zotero.

## Runtime Requirements

- Zotero desktop is running locally
- the local Connector API is reachable
- Python 3 is available
- the current repository copy of `shared/scripts/push_to_zotero.py` is accessible

## Inputs

- one `dataCid`
- or multiple `dataCid` values

## Workflow

1. For each `dataCid`, fetch the Scholar cite dialog to locate the BibTeX export URL.
2. Open the BibTeX URL in the browser context, because direct fetches may hit CORS issues.
3. Read the BibTeX text from the loaded page.
4. Normalize the BibTeX fields into the JSON shape expected by `shared/scripts/push_to_zotero.py`.
5. Save the JSON to a temporary file inside the current workspace or `/tmp`.
6. Run:

```bash
python3 shared/scripts/push_to_zotero.py /path/to/generated.json
```

7. Report which records were saved and which PDF attachments were skipped.

## Rules

- Use `fullTextUrl` from the current Scholar result as `pdfUrl` when available.
- Be explicit that Scholar BibTeX is often incomplete for DOI and abstract fields.
- For batch export, prefer one JSON batch over multiple single-item pushes.
