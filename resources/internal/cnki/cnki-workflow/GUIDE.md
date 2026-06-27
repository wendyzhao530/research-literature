# CNKI Workflow

Use this internal guide for multi-step CNKI tasks that span more than one low-level action.

## Capabilities

- literature search
- advanced filtering
- page parsing and navigation
- paper detail extraction
- journal lookup and indexing
- issue contents
- download
- export

## Workflow Rules

1. Start with the minimum path that satisfies the user's goal.
2. Preserve `exportId` values through search and export flows.
3. Stop immediately on Tencent slider CAPTCHA and ask the user to solve it manually.
4. Match the user's language in the response.
