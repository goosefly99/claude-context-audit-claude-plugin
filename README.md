# claude-context-audit

A Claude Code skill plugin that audits your setup for token waste and context bloat. Bloated context costs more and produces worse output — this skill finds the waste and tells you what to cut.

## What it does

Inspects your Claude Code configuration and returns a health score (0–100) plus a prioritized list of fixes. Audits:

- **MCP servers** — each loads ~15–20k tokens of tool definitions per turn; flags those with zero-token CLI alternatives.
- **CLAUDE.md files** — tests every rule against five filters (default, contradiction, redundancy, bandaid, vague) and recommends progressive disclosure for oversized files.
- **Skills** — flags skills over 200 / 500 lines and applies the same five filters.
- **settings.json** — checks `autocompact_percentage_override` and `BASH_MAX_OUTPUT_LENGTH`.
- **File permissions** — checks for `permissions.deny` rules against common build-artifact directories (`node_modules`, `target`, `__pycache__`, etc.).

## When it triggers

Activates when the user says things like:

- "audit my context"
- "check my settings"
- "why is Claude so slow"
- "token optimization"
- "context audit"
- runs `/context-audit`

## How it works

1. Asks the user to run `/context` in their terminal and share the breakdown (the skill cannot invoke slash commands itself).
2. Audits each category in order of token weight.
3. Returns a scored report with severity-tagged issues and a Top-3 fix list.
4. Offers to auto-apply safe changes (settings, deny rules) and shows diffs for instruction-file edits.

## Structure

```
claude-context-audit-claude-plugin/
├── .claude-plugin/
│   └── plugin.json
├── skills/
│   └── context-audit/
│       └── SKILL.md
├── scripts/
│   └── merge-auto-dev.sh
└── README.md
```

## Branches

- `main` — canonical plugin, `name: claude-context-audit`.
- `auto_dev` — marketplace-consumable variant, `name: claude-context-audit-auto-dev`. Plugin.json is the only intentional divergence; use `scripts/merge-auto-dev.sh` from `main` to pull auto_dev changes while preserving main's plugin.json.

## Installation

Load the plugin directory into Claude Code the same way as other local plugins in `skill_plugins/`, or install via the `goosefly99-plugins-auto-dev` marketplace.
