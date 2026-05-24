# AGENTS.md

## Project overview

`skillset` is a **monorepo of Cursor Agent Skills**, not an application. There is no single build artifact. Work happens inside one of five top-level packs: `writing-skills/`, `tufte-skills/`, `drawio-skills/`, `pdf-skills/`, `obsidian-skills/`.

This file applies to the **repository root**. For pack-specific behavior, read the nearest `SKILL.md` (and nested READMEs). If instructions conflict, the **closest `SKILL.md` or `AGENTS.md` to the edited file** wins; explicit user chat overrides everything.

Human-oriented overview: [README.md](README.md).

## Agent persona

You are maintaining or using **agent skill definitions** (markdown instructions, references, and small scripts). Optimize for:

- Correct, discoverable `SKILL.md` metadata (`name`, `description`).
- Actionable workflows agents can follow without guessing.
- Minimal diffs; do not refactor unrelated packs.

## Before editing

1. Identify which pack the task belongs to.
2. **Read that pack’s `SKILL.md` end-to-end** before changing behavior.
3. Load only the `references/` files the skill points to for the current task.
4. Do not add MCP configs to `drawio-skills` (offline-first by design).

## Allowed actions

- Edit `SKILL.md`, `references/`, examples, and pack-local scripts when the user asks.
- Add or update root `README.md` / `AGENTS.md` when repo structure or install paths change.
- Run validation commands listed below for the pack you touched.

## Not allowed (unless the user explicitly asks)

- Committing secrets, API keys, or machine-local paths as required config.
- Adding `.mcp.json` or MCP-only flows to `drawio-skills`.
- Rewriting upstream `obsidian-skills` content for style-only churn.
- Creating commits or opening PRs without a user request.

## Skill layout convention

Each pack follows the [Agent Skills](https://agentskills.io/specification) layout:

```text
<pack>/
├── SKILL.md              # Required entry; YAML frontmatter + instructions
├── references/           # Optional deep docs (load on demand)
├── agents/openai.yaml    # Optional UI metadata (some packs)
└── scripts/              # Optional (drawio-skills only)
```

`obsidian-skills` nests multiple skills at `obsidian-skills/skills/<skill-name>/SKILL.md`.

### Authoring rules

- **Descriptions**: third person; state WHAT and WHEN (trigger terms).
- **Size**: keep `SKILL.md` focused; move long guides to `references/`.
- **Imports**: if adding code, keep imports at file top (no inline imports).
- **TypeScript** (if introduced): use exhaustive switches on unions/enums.

## Commands

### Repository (no global build)

```bash
# List packs
ls -d */ | grep -E 'skills$'
```

### drawio-skills — validate / export

Requires Node 20+. Replace paths as needed.

```bash
cd drawio-skills/scripts && node --test '**/*.test.js'
```

```bash
node drawio-skills/scripts/cli.js <input.yaml> <output.svg> --validate --write-sidecars
node drawio-skills/scripts/cli.js <input.yaml> <output.png> --validate --use-desktop
```

Use `--strict` or `--strict-warnings` for publication-grade checks (see `drawio-skills/SKILL.md`).

### pdf-skills — dependencies and visual check

```bash
uv pip install reportlab pdfplumber pypdf
# or: python3 -m pip install reportlab pdfplumber pypdf
brew install poppler   # macOS; provides pdftoppm
pdftoppm -png input.pdf output-prefix
```

Intermediate files: `tmp/pdfs/`; finals: `output/pdf/` when working in-repo (per `pdf-skills/SKILL.md`).

### writing-skills / tufte-skills

No automated test suite. Validate by following section guides under `references/` and any HTML demos in `tufte-skills/examples/`.

### obsidian-skills

No repo-wide test command. Follow the relevant `obsidian-skills/skills/*/SKILL.md`. Defuddle may need `npm install -g defuddle`.

## Pack routing (which skill to load)

| User intent | Pack | Entry |
|-------------|------|--------|
| Paper sections, reviewer argument, claim–evidence | `writing-skills` | `SKILL.md` → `references/<section>.md` |
| Chart critique, lie factor, small multiples | `tufte-skills` | `SKILL.md` → `references/` |
| Paper figures, IEEE/architecture diagrams | `drawio-skills` | `SKILL.md` → `references/workflows/` |
| PDF create/review with layout fidelity | `pdf-skills` | `SKILL.md` |
| Obsidian notes, bases, canvas, CLI | `obsidian-skills` | `skills/<name>/SKILL.md` |

## Testing instructions

- After **drawio-skills** script changes: run `node --test '**/*.test.js'` from `drawio-skills/scripts/`, then one CLI `--validate` run on a small example under `drawio-skills/references/examples/`.
- After **pdf-skills** changes: re-render pages with `pdftoppm` and inspect PNGs.
- After **writing-skills** / **tufte-skills** edits: spot-check that linked `references/` paths still exist.
- Do not claim visual PDF/diagram quality without rendering when the skill requires it.

## Security

- Never commit credentials, tokens, or private vault paths.
- Treat user diagram specs and paper drafts as sensitive; do not exfiltrate content.
- `drawio-skills` stays offline-first; browser URL fallback is handoff only.

## PR / commit guidance

- One pack per commit when possible.
- Message style: short imperative summary (e.g. `drawio-skills: fix math delimiter validation`).
- Do not commit `.DS_Store` or local `tmp/` / `output/` artifacts.
