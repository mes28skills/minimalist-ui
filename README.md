# minimalist-ui

Minimalist Notion × OpenAI style UI/UX design library as an OpenClaw skill.

Built for teams that want clean, high-signal interfaces: strong hierarchy, low visual noise, fast implementation, and production-ready UX specs.

## What This Repo Contains

- `skill/` — source skill directory
  - `SKILL.md`
  - `references/design-tokens.md`
  - `references/layout-patterns.md`
  - `references/component-specs.md`
  - `references/qa-checklist.md`
- `minimalist-ui.skill` — packaged artifact for fast install/import

## Quick Install (Local)

If you already have OpenClaw skills folder:

```bash
cp -R skill ~/.openclaw/workspace/skills/minimalist-ui
```

Then restart OpenClaw gateway:

```bash
openclaw gateway restart
```

## Use It

When you ask for UI/UX help, trigger with prompts like:

- "Use minimalist-ui to design this dashboard"
- "Apply minimalist-ui principles to this chat app"
- "Create a clean Notion/OpenAI style layout with specs"

## ClawdHub-Ready Packaging

This repo includes `minimalist-ui.skill` so you can publish quickly.

### Optional: Rebuild package

```bash
python3 /usr/local/lib/node_modules/openclaw/skills/skill-creator/scripts/package_skill.py ./skill .
```

This regenerates `minimalist-ui.skill` from `skill/`.

## Publish to ClawdHub (Fast Path)

> Exact command may vary by your installed ClawdHub CLI version.

Typical flow:

```bash
# 1) authenticate
clawdhub login

# 2) publish packaged skill
clawdhub publish ./minimalist-ui.skill
```

If your CLI uses a different command set, run:

```bash
clawdhub --help
```

## Design Philosophy

- Clarity over decoration
- Typographic hierarchy over color noise
- One primary action per screen
- Operator-friendly density with strong readability
- Pass/fail QA before shipping

## License

MIT
