# AGENTS.md

## Project overview

`banhxeo_skillset` is a monorepo of reusable Agent Skills, not an application.
Each top-level skill pack is self-contained and follows the Agent Skills layout.

## Working rules

- Identify the pack the task belongs to and read its `SKILL.md` end-to-end before
  changing behavior.
- Load only references that the selected `SKILL.md` points to for the current task.
- Keep changes inside the requested pack unless repository structure or routing
  documentation must also change.
- Do not add secrets, credentials, machine-local paths as required configuration,
  or unrelated harness dependencies.
- Do not create commits or open pull requests unless the user asks.

## Skill layout

```text
<skill-name>/
├── SKILL.md
├── agents/openai.yaml    # Optional harness metadata
├── references/          # Optional, loaded on demand
├── scripts/             # Optional deterministic helpers
└── assets/              # Optional output resources
```

Descriptions must use third person and state both what the skill does and when it
applies. Keep `SKILL.md` focused; move substantial conditional guidance into
`references/`. Do not create placeholder files or unused directories.

## Validation

For every new or changed skill:

1. Run the available Agent Skills or harness-specific validator.
2. Confirm the skill name matches its folder and metadata.
3. Confirm no scaffold placeholders remain.
4. Check that every referenced file exists and every added script runs.
5. Keep testing proportional to the change; do not add permanent tests for simple
   instruction-only edits unless the repository already uses them.

## Current routing

| User intent | Pack |
|-------------|------|
| Complete, scoped, well-sourced agent delivery | `agent-response-discipline/` |
| Interactive reconstruction and stress-testing of technical reasoning | `rigorous-socratic-tutor/` |
