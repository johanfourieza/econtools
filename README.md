# EconTools

Custom skills for [Claude Code](https://claude.com/claude-code) designed for economics research workflows.

This folder is the development home for two skills (`diebolt`, `tyler`) that have subfolders below.

## Skills in this folder

Each of these has a subfolder here that mirrors the installed copy in `~/.claude/skills/`. Edits made here are the source of truth.

### Diebolt — `diebolt/`

A simulated peer review system for economics working papers, named in honour of [Claude Diebolt](https://en.wikipedia.org/wiki/Claude_Diebolt) — Research Professor at CNRS, Director of BETA, and founding Managing Editor of *Cliometrica* — whose editorial generosity gave Johan Fourie and Dieter von Fintel their first chance with their 2010 *Cliometrica* paper on inequality in the Cape Colony, and who has been a steadfast supporter of work at Stellenbosch ever since.

Diebolt creates a panel of independent referee agents — each with a distinct subspecialisation, personality, and fictitious university affiliation — who review your paper in isolation, with strict information barriers mirroring real peer review. An editor synthesises their feedback into a prioritised briefing. You choose which changes to implement, and the tool revises your LaTeX files accordingly. Accepted papers are signed off with Claude Diebolt's own *Que la force*.

The `diebolt/` folder is both source and runtime state:

- `skill.md` — the skill definition (mirrored to `~/.claude/skills/diebolt/`)
- `gurus/` — individual referee persona files
- `guru_registry.json` — registry of all reviewer personas
- `review_log.json` — history of reviews performed

**Usage:** `/diebolt`

### Tyler — `tyler/`

A literature-review helper that converts a folder of academic PDFs into a token-efficient markdown wiki, so Claude Code can read the papers cheaply when working on a project. Named in honour of economist Tyler Cowen — a famously voracious reader whose [Marginal Revolution](https://marginalrevolution.com) blog pioneered the practice of rapid, generous synthesis across fields.

Point Tyler at a folder of PDFs and it produces one `.md` file per paper plus a `summary.txt` index, letting you load literature into context without burning tokens on raw PDF parsing.

The `tyler/` folder contains:

- `SKILL.md` — the skill definition
- `convert.py` — the PDF-to-markdown conversion script
- `summary.txt` — template/example summary index

**Usage:** `/tyler`

## License

MIT for everything in this repository except the `kabbo/` folder, which is not covered by the MIT licence.
