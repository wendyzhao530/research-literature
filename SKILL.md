---
name: research-literature
description: Use when the user needs one public literature workflow entry that routes Chinese literature to CNKI internal guides and English literature to Google Scholar internal guides, with strict PDF gates for reading and comparison.
---

# Research Literature

This is the only public literature skill. CNKI and Google Scholar exist only as internal guide bundles under `resources/internal/` and must not be treated as separate public skills.

## 1. Core Position

- Expose one public skill only: `research-literature`
- Keep CNKI and Google Scholar as internal guides
- Keep reading and comparison inside this skill as task types, not separate public skills

## 2. Supported Task Types

Only these task types are valid:

- search
- detail
- download
- export
- reading
- comparison

If the user has not made the task type explicit, do not execute a literature operation. Ask them to choose one task type first.

Requests such as “整理文献”, “帮我处理一下这些文章”, or “帮我看一下文献” are ambiguous and must be clarified before execution.

## 3. Route Selection

After task type is clear, determine whether the request is for Chinese or English literature.

Route to CNKI when the request clearly involves:

- Chinese topic terms
- Chinese journal names
- CNKI, CSSCI, 北大核心, CSCD
- Chinese author names

Route to Google Scholar when the request clearly involves:

- English topic terms
- English journal names
- DOI, cited by, Scholar
- English author names

If the route is not clear, ask the user to specify Chinese or English literature. Do not run both routes in parallel.

## 4. Internal Dependency Rules

### Chinese Route

Use internal guides under `resources/internal/cnki/`.

### English Route

Use internal guides under `resources/internal/google-scholar/`.

### Reading Subflow

Use `resources/literature-reading.md`.

### Comparison Subflow

Use `resources/compare-template.xlsx`.

## 5. Task Boundaries

Do not auto-upgrade one task type into another.

- search does not imply download
- download does not imply reading
- reading does not imply comparison
- comparison does not imply review writing

## 6. Search Rules

- Search returns structured candidate literature only.
- Search stops after returning candidates.
- Search does not automatically create output files unless the user explicitly asks for files.

## 7. Detail Rules

- Detail returns structured metadata for one paper or one journal.
- Detail stops after returning metadata.
- Detail does not automatically trigger download, reading, or comparison.

## 8. Download Rules

- Download only obtains the original PDF or triggers download.
- Download stops after reporting download status or full-text access status.
- If download fails, report the failure reason explicitly.

## 9. Export Rules

- Export only performs Zotero or citation-format export.
- Export stops after reporting export status.
- Export does not automatically trigger reading or comparison.
- If the user asks to export to Zotero but does not specify a target Zotero collection, default to a collection named `codex_<YYYY_mm_dd>`.

## 10. Reading Rules

Reading must be based on the original PDF.

- If the user has already provided the original PDF, enter reading directly.
- If the user has not provided a PDF, obtain the original PDF first.
- Without a PDF, do not generate a formal reading result.
- Do not present abstract-only or webpage-only summaries as formal reading outputs.
- One paper must produce one independent reading note file.
- If the user provides multiple papers, generate one Markdown file per paper.
- Unless the user explicitly asks for a summary report, do not merge multiple papers into one reading file.
- Recommend processing no more than 3 papers per batch for formal reading.
- Formal reading may process at most 5 papers per batch.
- If the user provides more than 5 papers for formal reading, stop and ask them to split the request into smaller batches.

Reading stops after producing the formal reading note files for the current batch.

## 11. Comparison Rules

Comparison must be based on the original PDF.

- If the user has already provided one PDF or multiple PDFs, enter comparison directly.
- If the user has not provided PDFs, obtain the original PDFs first.
- Only literature with original PDFs may enter the formal comparison workbook.
- Comparison can begin with one paper. Two or more papers are not required.
- Do not present title-only or abstract-only comparisons as formal comparison outputs.

Comparison stops after writing or appending the workbook rows.

## 12. PDF Gate Rules

For reading and comparison, PDF is a hard gate.

- user already gave PDF -> go directly to the next step
- user did not give PDF -> get PDF first
- no PDF available -> do not generate formal reading or formal comparison output

Only outputs based on original PDFs may be treated as formal reading or comparison results.

## 13. Comparison Template Rules

Use only the simplified schema derived from the original `抽检` fields:

- 题目
- 期刊
- 年份
- 被解释变量Y
- 解释变量X
- 面板
- 因果设计
- 实证模型
- 机制检验
- 基本结论
- 其他

The output workbook sheet name does not need to preserve `抽检`; `Sheet1` is acceptable for generated output.

Do not add fields beyond this schema.

If a field cannot be extracted with confidence, leave it blank instead of inventing content.

## 14. Default Output Path

Use one output directory:

```text
literature-output/
```

Defaults:

- reading output: one file per paper, named `literature-output/解读_YYYY-MM-DD_<first_author>_<year>_<slug>.md`
- comparison output: `literature-output/对比_YYYY-MM-DD.xlsx`

Search and detail usually return results in chat without creating files.

## 15. Installation and Visibility Rules

- Only `research-literature` should appear in the installed Codex skill list.
- No file under `resources/internal/` may be named `SKILL.md`.
- CNKI, Google Scholar, reading resources, and comparison template must remain internal resources inside this skill package.
