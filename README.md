# read-pdfs

A Claude [Agent Skill](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
for reading PDFs efficiently. No more burning quota and tokens dumping whole PDFs
into context.

## What it does

1. **Ingest once** — converts a PDF into a self-contained workspace folder:
   structured Markdown (text, headings, tables) plus the original PDF and a
   `manifest.json`.
2. **Placeholders, not pixels** — every image, figure, chart, or diagram becomes
   a small page-anchored placeholder (`🖼 [[fig:p4:1]]`) instead of being embedded.
3. **Render on demand** — when a visual actually needs to be seen, only that one
   page is rendered to a PNG.

Token cost then scales with *what you look at*, not with the size of the PDF.

## Install

This is a Skill: place this folder where your Claude environment discovers skills
(e.g. `~/.claude/skills/read-pdfs`, or a plugin's `skills/` directory), then
install the Python dependencies:

```bash
pip install -r requirements.txt
```

## Use

In Claude, just ask to read/summarize/analyze a PDF and the skill triggers. To run
the scripts directly:

```bash
# 1. Convert a PDF into a workspace folder (report/ next to the PDF)
python scripts/pdf_to_markdown.py path/to/report.pdf

# 2. Read report/report.md (text + figure index + placeholders)

# 3. Render a page only when you must see a visual, then open the PNG
python scripts/render_page.py path/to/report 4
```

## Layout

```
read-pdfs/
├── SKILL.md                      # skill instructions + frontmatter
├── requirements.txt
├── scripts/
│   ├── pdf_to_markdown.py        # PDF -> Markdown workspace with placeholders
│   └── render_page.py            # render specific page(s) to PNG on demand
├── references/
│   ├── placeholders.md           # placeholder/token format + figure index
│   └── conversion-internals.md   # heuristics, tuning, DPI, OCR, troubleshooting
└── evals/
    └── evals.json                # test scenarios
```

## Dependencies

[`pymupdf4llm`](https://github.com/pymupdf/pymupdf4llm) (structured Markdown) and
[`pymupdf`](https://github.com/pymupdf/PyMuPDF) (rendering & extraction). Note that
PyMuPDF is licensed AGPL-3.0 / commercial; review its license before redistributing.
