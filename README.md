# smart-plugin-router

A Claude Code skill that routes any task to the best available plugin, installs it if missing, and disables it after use — all within one session via `/reload-plugins`.

## What it does

1. **Analyses the task** — matches keywords against a routing table of 37 plugins
2. **Searches if no match** — checks marketplace catalog, local skills, and GitHub
3. **Always asks confirmation** before installing, enabling, or using a plugin
4. **Activates** via `/plugin install` + `/reload-plugins` (no restart needed)
5. **Cleans up on request** — disables and reloads

## Installation

```bash
cp -r SKILL.md plugin-catalog.md ~/.claude/skills/smart-plugin-router/
```

## Usage

Just describe your task to Claude Code. If this skill is loaded, Claude will automatically route to the appropriate plugin and ask for confirmation before doing anything.

## Files

- `SKILL.md` — main skill with phases and routing table
- `plugin-catalog.md` — full catalog of all 37 marketplace plugins with keywords
