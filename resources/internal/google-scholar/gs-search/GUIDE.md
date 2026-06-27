# Google Scholar Search

Use this internal guide when the user wants paper discovery on Google Scholar.

## Prerequisites

- Chrome DevTools MCP is available
- A Chrome or Chromium tab can be opened to `scholar.google.com`

## Workflow

1. Use `mcp__chrome_devtools__new_page` or `mcp__chrome_devtools__navigate_page` to open:
   `https://scholar.google.com/scholar?q={URL_ENCODED_QUERY}&hl=en&num=10`
2. Use `mcp__chrome_devtools__evaluate_script` to wait for results, detect CAPTCHA, and scrape the page.
3. Return a numbered result list with:
   - title
   - authors
   - journal/year text
   - citation count
   - `dataCid`
   - full-text link when present
4. Tell the user they can continue with `gs-pagination`, `gs-cited-by`, `gs-fulltext`, or `gs-export-zotero`.

## Extraction Script

```javascript
async () => {
  for (let i = 0; i < 20; i++) {
    if (document.querySelector('#gs_res_ccl') || document.querySelector('#gs_captcha_ccl')) break;
    await new Promise((r) => setTimeout(r, 500));
  }

  if (document.querySelector('#gs_captcha_ccl') || document.body.innerText.includes('unusual traffic')) {
    return { error: 'captcha', message: 'Google Scholar requires CAPTCHA verification. Ask the user to complete it in the browser, then retry.' };
  }

  const items = document.querySelectorAll('#gs_res_ccl .gs_r.gs_or.gs_scl');
  const results = Array.from(items).map((item, i) => {
    const titleEl = item.querySelector('.gs_rt a');
    const meta = item.querySelector('.gs_a')?.textContent || '';
    const parts = meta.split(' - ');
    const citedByEl = item.querySelector('.gs_fl a[href*="cites"]');
    const relatedEl = item.querySelector('.gs_fl a[href*="related"]');
    const versionsEl = item.querySelector('.gs_fl a[href*="cluster"]');

    return {
      n: i + 1,
      title: titleEl?.textContent?.trim() || item.querySelector('.gs_rt')?.textContent?.trim() || '',
      href: titleEl?.href || '',
      authors: parts[0]?.trim() || '',
      journalYear: parts[1]?.trim() || '',
      citedBy: citedByEl?.textContent?.match(/\d+/)?.[0] || '0',
      citedByUrl: citedByEl?.href || '',
      dataCid: item.getAttribute('data-cid') || '',
      fullTextUrl: (item.querySelector('.gs_ggs a') || item.querySelector('.gs_or_ggsm a'))?.href || '',
      snippet: item.querySelector('.gs_rs')?.textContent?.trim()?.substring(0, 220) || '',
      relatedUrl: relatedEl?.href || '',
      versionsUrl: versionsEl?.href || '',
    };
  });

  return {
    total: document.querySelector('#gs_ab_md')?.textContent?.trim() || '',
    currentUrl: window.location.href,
    results,
  };
}
```

## Output Contract

- Always show `dataCid`
- Always show citation count
- Highlight `fullTextUrl` when present
- If CAPTCHA appears, stop and ask the user to solve it manually
