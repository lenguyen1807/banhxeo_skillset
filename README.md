# banhxeo skillset

A workspace for reusable Agent Skills that can operate across different agent
harnesses. Each top-level pack is self-contained and has a `SKILL.md` entry point.

## Skill packs

| Pack | Skill name | Use when |
|------|------------|----------|
| [agent-response-discipline](agent-response-discipline/) | `agent-response-discipline` | An agent must deliver a complete, scoped, well-sourced response or implementation |
| [rigorous-socratic-tutor](rigorous-socratic-tutor/) | `rigorous-socratic-tutor` | A learner wants difficult mathematical or technical reasoning reconstructed and stress-tested interactively |

## Repository layout

```text
banhxeo_skillset/
├── agent-response-discipline/
│   ├── SKILL.md
│   └── agents/openai.yaml
├── rigorous-socratic-tutor/
│   ├── SKILL.md
│   ├── agents/openai.yaml
│   └── references/
├── README.md
└── AGENTS.md
```

Add future skills as separate top-level packs. Keep product-specific metadata
optional so the core `SKILL.md` instructions remain portable.
