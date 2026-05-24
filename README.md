# banhxeo skillset

A curated collection of Agent Skills for research, writing, visualization, and knowledge work. Each top-level folder is a self-contained skill pack with a `SKILL.md` entry point, optional `references/`, and (where applicable) runnable scripts.

## Skill packs

| Pack | Skill name | Use when |
|------|------------|----------|
| [writing-skills](writing-skills/) | `research-paper-writing` | Drafting or revising ML/CV/NLP papers (abstract, intro, method, experiments, reviewer-facing argument) |
| [tufte-skills](tufte-skills/) | `tufte-skill` | Designing, critiquing, or redesigning charts with Tufte-inspired integrity and density |
| [drawio-skills](drawio-skills/) | `drawio-academic-skills` | Publication-ready draw.io figures (YAML spec, offline bundle, academic export checks) |
| [pdf-skills](pdf-skills/) | `pdf` | Reading, creating, or reviewing PDFs with layout-aware visual checks |
| [obsidian-skills](obsidian-skills/) | `obsidian-markdown`, `obsidian-bases`, `json-canvas`, … | Obsidian vaults, Bases, Canvas, CLI, and Defuddle extraction |

See each pack’s `SKILL.md` for full workflows. Pack-specific human docs: [drawio-skills/README.md](drawio-skills/README.md), [obsidian-skills/README.md](obsidian-skills/README.md).

## Repository layout

```text
skillset/
├── writing-skills/     # Academic paper writing (references + examples)
├── tufte-skills/       # Tufte visualization principles + HTML demos
├── drawio-skills/      # YAML → draw.io CLI, assets, references
├── pdf-skills/         # PDF generation and visual review
├── obsidian-skills/    # Obsidian ecosystem (nested skills/)
├── README.md
└── AGENTS.md           # Instructions for coding agents in this repo
```

## Requirements by pack

| Pack | Runtime / tools |
|------|------------------|
| writing-skills | None (markdown references only) |
| tufte-skills | None (optional HTML examples in `examples/`) |
| pdf-skills | Python 3; `reportlab`, `pdfplumber`, `pypdf`; Poppler (`pdftoppm`) for visual checks |
| drawio-skills | Node 20+; optional [draw.io Desktop](https://www.drawio.com/) for PNG/PDF/JPG export |
| obsidian-skills | Varies by skill; see each `skills/*/SKILL.md` |

## License and upstream

Individual packs may carry their own licenses and upstream URLs (for example `drawio-skills` credits [bahayonghang/drawio-skills](https://github.com/bahayonghang/drawio-skills); `obsidian-skills` is based on [kepano/obsidian-skills](https://github.com/kepano/obsidian-skills)). Check each pack’s `SKILL.md` and README before redistributing.
