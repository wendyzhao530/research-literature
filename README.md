# research-literature

Codex skill for literature discovery, PDF-gated paper reading, and structured literature comparison.

## What It Does

- Exposes one public skill: `research-literature`
- Routes Chinese literature tasks to internal CNKI guides
- Routes English literature tasks to internal Google Scholar guides
- Supports six explicit task types: `search`, `detail`, `download`, `export`, `reading`, and `comparison`
- Requires original PDFs before producing formal reading notes or comparison workbooks
- Uses a fixed comparison schema and bundled Excel template

## Package Layout

```text
research-literature/
├── SKILL.md
├── README.md
└── resources/
    ├── compare-template.xlsx
    ├── literature-reading.md
    └── internal/
        ├── cnki/
        ├── google-scholar/
        └── scripts/
```

Only `SKILL.md` is the public skill entrypoint. Files under `resources/internal/` are implementation guides and should remain internal resources.

## Install

Copy this directory into your Codex skills directory:

```bash
cp -R research-literature ~/.codex/skills/
```

Restart Codex or reload skills after installation.

## Notes

- Do not rename internal guide files to `SKILL.md`; they are intentionally not separate public skills.
- For `reading` and `comparison`, formal outputs must be based on original PDFs.
- Default generated outputs belong under `literature-output/`.
