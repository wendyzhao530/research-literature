# CNKI Download

Use this internal guide when the user wants to download a paper from CNKI.

## Workflow

1. Open the paper detail page if needed.
2. Detect CAPTCHA and login state.
3. Prefer PDF when available; otherwise fall back to CAJ.
4. Click the download link and tell the user the browser download has been triggered.

## Rules

- Never pretend a download worked if the page shows not-logged-in state.
- Tell the user to log in manually if permissions are missing.
