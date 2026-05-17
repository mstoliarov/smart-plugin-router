---
name: smart-plugin-router
description: Use when a task requires a specific plugin, MCP server, CLI tool, or skill that may not be installed — searches marketplace and GitHub, asks confirmation before installing or activating anything, applies changes via /reload-plugins, then disables after task completion
---

# Smart Plugin Router

Route any task to the best available plugin, install it if missing, activate it with confirmation, and clean up when done — all within a single session via `/reload-plugins`.

## Phases

### Phase 1 — Analyse & Search

1. Extract task intent from user's message (keywords, context, tool names)
2. Match against the routing table below
3. If no match — search:
   - Local marketplace: `find /root/.claude/plugins/marketplaces/claude-plugins-official -name "plugin.json" | xargs grep -li "<keyword>"`
   - Installed skills: `ls ~/.claude/skills/`
   - GitHub: WebSearch `site:github.com "claude-code" plugin "<keyword>"`
4. Present candidates: name, description, source (marketplace / GitHub / local skill)

### Phase 2 — Confirmation (ALWAYS required)

Never install, enable, or use a plugin without explicit user confirmation.

| Plugin state | Ask |
|---|---|
| Not installed | "Found plugin **X** — _description_. Install and enable? (yes / no / show alternatives)" |
| Installed, disabled | "Plugin **X** is installed but disabled. Enable it for this task? (yes / no)" |
| Installed and active | "Plugin **X** is already running. Use it for this task? (yes / no)" |

If the user answers "show alternatives" — display other candidates and repeat confirmation.

### Phase 3 — Install & Activate

Run only after user confirms.

```bash
# If not installed
/plugin install <name>@claude-plugins-official

# If installed but disabled — edit ~/.claude/settings.json
# Set enabledPlugins.<name> = true

# Apply changes immediately (no restart needed)
/reload-plugins
```

Confirm to user: "Plugin **X** is now active. You can use it."

### Phase 4 — Cleanup (on request)

When user says "done", "task complete", "disable the plugin", "clean up":

```bash
/plugin disable <name>
/reload-plugins
```

Confirm: "Plugin **X** disabled."

---

## Routing Table

| Task keywords | Plugin | Marketplace |
|---|---|---|
| figma, design, макет, wireframe, прототип | `figma` | external |
| github, PR, pull request, issue, репозиторий | `github` | external |
| gitlab, MR, merge request, CI/CD | `gitlab` | external |
| playwright, браузер, browser, e2e, скриншот | `playwright` | external |
| telegram, бот, messaging | `telegram` | external |
| discord, канал, сервер | `discord` | external |
| asana, задача, project management | `asana` | external |
| linear, issue, sprint, backlog | `linear` | external |
| firebase, firestore, cloud functions | `firebase` | external |
| laravel, php, artisan, eloquent | `laravel-boost` | external |
| terraform, IaC, infrastructure | `terraform` | external |
| serena, refactor, code analysis, LSP | `serena` | external |
| context7, документация, library docs | `context7` | external |
| frontend, UI/UX, компонент, дизайн кода | `frontend-design` | internal |
| code review, ревью, PR review | `code-review` | internal |
| simplify, упростить код, refactor | `code-simplifier` | internal |
| git, commit, push | `commit-commands` | internal |
| feature, фича, разработка | `feature-dev` | internal |
| hook, автоматизация поведения | `hookify` | internal |
| MCP, build MCP server | `mcp-server-dev` | internal |
| skill, создать скилл, evals | `skill-creator` | internal |
| playground, HTML demo | `playground` | internal |
| безопасность, security | `security-guidance` | internal |

---

## Search Beyond the Routing Table

If the task doesn't match any row:

```bash
# 1. Search local marketplace catalog
find /root/.claude/plugins/marketplaces/claude-plugins-official -name "plugin.json" \
  | xargs grep -li "<keyword>"

# 2. Check installed skills
ls ~/.claude/skills/

# 3. Search GitHub (via WebSearch)
# Query: site:github.com "claude-code" plugin "<keyword>"
```

Show the top 3 candidates to the user with a brief description of each.

---

## Reference

Full plugin catalog with all keywords: see `plugin-catalog.md` (co-located with this skill).

Check current plugin status:
```bash
cat ~/.claude/settings.json | python3 -c "import json,sys; s=json.load(sys.stdin); print(json.dumps(s.get('enabledPlugins',{}), indent=2))"
cat ~/.claude/plugins/installed_plugins.json | python3 -c "import json,sys; p=json.load(sys.stdin); [print(k) for k in p]"
```
