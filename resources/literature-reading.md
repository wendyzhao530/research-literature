# Literature Reading Guide

This internal resource is derived from the existing `paper-reading-my` workflow and is used only when the public `research-literature` skill enters the `reading` task type.

## Goal

Turn a provided paper, PDF, article text, or article link into a professional Chinese reading note for economics and management readers with strong econometric discipline.

## Core Output Rules

- Write in Chinese
- Keep terminology consistent
- Focus on research question, data, identification, model, mechanism, robustness, and core findings
- Save the final reading note as Markdown under `literature-output/`
- One paper must produce one independent Markdown reading note
- If the input contains multiple papers, process them paper by paper and create one file per paper
- Unless the user explicitly asks for a combined summary, do not merge multiple papers into one reading file
- Recommend no more than 3 papers per formal reading batch
- Formal reading may process at most 5 papers per batch
- If the user provides more than 5 papers, stop and ask for batch splitting before continuing

## Default Output Naming Rule

Primary pattern:

`literature-output/解读_YYYY-MM-DD_<first_author>_<year>_<slug>.md`

Fallback rules:

- If `first_author` is unavailable, omit that segment
- If `year` is unavailable, omit that segment
- If metadata is incomplete, fall back to `literature-output/解读_YYYY-MM-DD_<slug>.md`
- If two files would still collide, append `_02`, `_03`, and so on

## Required Structure

1. 标题区
2. 导语区
3. 研究背景与问题
4. 数据来源与样本说明
5. 研究创新与核心贡献
6. 实证研究设计
7. 文献信息

## Reading Boundaries

- Reading does not automatically trigger comparison.
- Reading does not automatically export to Zotero.
- Reading does not launch a new search unless the user explicitly requests it.
- Reading for multiple papers remains a reading batch, not a comparison task.
- The batch ends after each paper in the batch has its own Markdown file.

## Writing Standard

Use the same high-rigor econometric reading standard as the source style reference when executing this subflow.
