# read-pdfs — token-efficient PDF reading skill for Claude

A [Claude Agent Skill](https://docs.claude.com/en/docs/agents/skills) that lets Claude read, search, summarize, quote, and extract tables from existing PDFs **without loading the whole file into context**.

One command builds a token-light workspace per PDF, reads the cheap Markdown, and only renders the page(s) whose visuals matter.

## Install

Install into any Agent Skills–compatible tool (Claude Code, etc.) via the [skills.sh](https://www.skills.sh) CLI:

```bash
npx skills add john-adeojo/read-pdfs
```

This copies the skill into your `.claude/skills/` directory. You can also clone this repo and run the scripts directly (see **Quick start**).

## The problem

A PDF dropped straight into context is expensive — often tens of thousands of tokens, much of it images you may not even need. This skill makes PDF reading **token-proportional to what you actually look at**.

## How it works

1. **Ingest once** — `pdf_to_markdown.py` converts the PDF into a workspace folder: the original, a Markdown rendering, and a `manifest.json`.
2. **Read the Markdown** — text, headings, and tables are extracted; images become lightweight placeholders.
3. **Render on demand** — only when a visual actually matters, render that single page to PNG and read it.

See [`skills/read-pdfs/SKILL.md`](skills/read-pdfs/SKILL.md) for the full skill instructions.

## Repository layout

```
read-pdfs/
├── skills/
│   └── read-pdfs/              # canonical skill (what `npx skills add` installs)
│       ├── SKILL.md            # the skill definition (instructions for Claude)
│       ├── requirements.txt    # Python deps: pymupdf4llm, pymupdf
│       ├── scripts/
│       │   ├── pdf_to_markdown.py   # PDF → Markdown workspace
│       │   └── render_page.py       # render selected page(s) → PNG
│       ├── references/
│       │   ├── placeholders.md
│       │   └── conversion-internals.md
│       └── evals/
│           ├── evals.json
│           └── fixtures/
│               ├── make_sample_pdf.py
│               └── sample.pdf
├── .claude/
│   └── skills/
│       └── read-pdfs/          # identical mirror, so the skill auto-loads when
│                               # using Claude Code inside this repo
└── README.md
```

> Both copies are identical. `skills/read-pdfs/` follows the skills.sh layout convention; `.claude/skills/read-pdfs/` is the standard Claude Code project location.

## Quick start

```bash
# 1. Install deps
pip install -r skills/read-pdfs/requirements.txt

# 2. Convert a PDF into a workspace
python skills/read-pdfs/scripts/pdf_to_markdown.py "path/to/report.pdf"

# 3. Read the generated .md, render pages as needed
python skills/read-pdfs/scripts/render_page.py "path/to/report" 4
```

## Requirements

- Python 3.8+
- `pymupdf4llm` and `pymupdf` (installed via `requirements.txt`)

## License

MIT © Brainqub3 — see [LICENSE](LICENSE)
