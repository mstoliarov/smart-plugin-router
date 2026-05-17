---
name: smart-plugin-router
description: Use when a task requires a specific plugin, MCP server, agent, CLI tool, or skill that may not be installed — searches marketplace and GitHub, asks confirmation before installing or activating anything, applies changes via /reload-plugins, then disables or deletes after task completion
---

# Smart Plugin Router

Route any task to the best available plugin or agent, install it if missing, activate it with confirmation, and clean up when done.

## Phases

### Phase 1 — Analyse & Search

1. Extract task intent from user's message (keywords, context, tool names)
2. Match against the routing table below — note the **Type** column (plugin vs agent)
3. If no match — search:
   - Local marketplace: `find /root/.claude/plugins/marketplaces/claude-plugins-official -name "plugin.json" | xargs grep -li "<keyword>"`
   - Installed agents: `ls ~/.claude/agents/ .claude/agents/ 2>/dev/null`
   - Installed skills: `ls ~/.claude/skills/`
   - GitHub: WebSearch `site:github.com "claude-code" agent OR plugin "<keyword>"`
4. Present candidates: name, type (plugin/agent), description, source

### Phase 2 — Confirmation (ALWAYS required)

Never install, enable, or use a plugin/agent without explicit user confirmation.

**Plugins:**

| State | Ask |
|---|---|
| Not installed | "Found plugin **X** — _description_. Install and enable? (yes / no / show alternatives)" |
| Installed, disabled | "Plugin **X** is installed but disabled. Enable it for this task? (yes / no)" |
| Installed and active | "Plugin **X** is already running. Use it for this task? (yes / no)" |

**Agents:**

| State | Ask |
|---|---|
| Not installed | "Found agent **X** — _description_. Download and install? (yes / no / show alternatives)" |
| Installed (global `~/.claude/agents/`) | "Agent **X** is installed globally. Use it for this task? (yes / no)" |
| Installed (local `.claude/agents/`) | "Agent **X** is installed in this project. Use it? (yes / no)" |

If the user answers "show alternatives" — display other candidates and repeat confirmation.

### Phase 3 — Install & Activate

Run only after user confirms.

**Plugin:**
```bash
# If not installed
/plugin install <name>@claude-plugins-official

# If installed but disabled
# Set enabledPlugins.<name> = true in ~/.claude/settings.json

# Apply immediately (no restart needed)
/reload-plugins
```

**Agent:**
```bash
# Download .md file from GitHub into project-local agents dir
# (project-local preferred — avoids polluting every session's context)
mkdir -p .claude/agents
curl -sL <raw-github-url> -o .claude/agents/<name>.md

# No reload needed — agents are discovered on next invocation
```

Confirm to user: "Plugin/agent **X** is ready. You can use it."

### Phase 4 — Cleanup (on request)

When user says "done", "task complete", "удали", "clean up":

**Plugin:**
```bash
/plugin disable <name>
/reload-plugins
```

**Agent:**
```bash
# Delete the file — agent disappears from context immediately
rm .claude/agents/<name>.md          # project-local
# or
rm ~/.claude/agents/<name>.md        # global
```

Confirm: "Plugin/agent **X** removed."

---

## Routing Table

### Plugins

| Task keywords | Plugin | Source |
|---|---|---|
| figma, design, макет, wireframe, прототип | `figma` | marketplace/external |
| github, PR, pull request, issue, репозиторий | `github` | marketplace/external |
| gitlab, MR, merge request, CI/CD | `gitlab` | marketplace/external |
| playwright, браузер, browser, e2e, скриншот | `playwright` | marketplace/external |
| telegram, бот, messaging | `telegram` | marketplace/external |
| discord, канал, сервер | `discord` | marketplace/external |
| asana, задача, project management | `asana` | marketplace/external |
| linear, issue, sprint, backlog | `linear` | marketplace/external |
| firebase, firestore, cloud functions | `firebase` | marketplace/external |
| laravel, php, artisan, eloquent | `laravel-boost` | marketplace/external |
| terraform, IaC, infrastructure | `terraform` | marketplace/external |
| serena, refactor, code analysis, LSP | `serena` | marketplace/external |
| context7, документация, library docs | `context7` | marketplace/external |
| frontend, UI/UX, компонент, дизайн кода | `frontend-design` | marketplace/internal |
| code review, ревью, PR review | `code-review` | marketplace/internal |
| simplify, упростить код, refactor | `code-simplifier` | marketplace/internal |
| git, commit, push | `commit-commands` | marketplace/internal |
| feature, фича, разработка | `feature-dev` | marketplace/internal |
| hook, автоматизация поведения | `hookify` | marketplace/internal |
| MCP, build MCP server | `mcp-server-dev` | marketplace/internal |
| skill, создать скилл, evals | `skill-creator` | marketplace/internal |
| playground, HTML demo | `playground` | marketplace/internal |
| безопасность, security | `security-guidance` | marketplace/internal |

### Agents

| Task keywords | Agent | Source | Install path |
|---|---|---|---|
| legal terms, privacy policy, ToS, terms of service, GDPR, CCPA | `legal-advisor` | [rohitg00/awesome-claude-code-toolkit](https://github.com/rohitg00/awesome-claude-code-toolkit/blob/main/agents/business-product/legal-advisor.md) | `.claude/agents/` |
| data privacy, compliance, HIPAA, data protection | `data-privacy-compliance` | [davila7/claude-code-templates](https://github.com/davila7/claude-code-templates/blob/main/cli-tool/components/skills/enterprise-communication/data-privacy-compliance/SKILL.md) | `~/.claude/skills/` (skill, not agent) |
| code review, ревью кода, quality | `code-reviewer` | [rohitg00/awesome-claude-code-toolkit](https://github.com/rohitg00/awesome-claude-code-toolkit/blob/main/agents/dev-tools/code-reviewer.md) | `.claude/agents/` |
| unit test, тесты, test generation, coverage | `test-generator` | [rohitg00/awesome-claude-code-toolkit](https://github.com/rohitg00/awesome-claude-code-toolkit/blob/main/agents/dev-tools/test-generator.md) | `.claude/agents/` |
| security audit, уязвимость, OWASP, pentest | `security-analyzer` | [rohitg00/awesome-claude-code-toolkit](https://github.com/rohitg00/awesome-claude-code-toolkit/blob/main/agents/dev-tools/security-analyzer.md) | `.claude/agents/` |
| API docs, документация API, openapi, swagger | `api-docs-writer` | [rohitg00/awesome-claude-code-toolkit](https://github.com/rohitg00/awesome-claude-code-toolkit/blob/main/agents/dev-tools/api-docs-writer.md) | `.claude/agents/` |
| performance, оптимизация, profiling, bottleneck | `performance-optimizer` | [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/02-testing-quality/performance-optimizer.md) | `.claude/agents/` |
| database, SQL, migration, схема БД | `database-architect` | [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/03-backend/database-architect.md) | `.claude/agents/` |

---

## Search Beyond the Routing Table

If the task doesn't match any row:

```bash
# 1. Search marketplace plugins
find /root/.claude/plugins/marketplaces/claude-plugins-official -name "plugin.json" \
  | xargs grep -li "<keyword>"

# 2. Check installed agents and skills
ls ~/.claude/agents/ .claude/agents/ 2>/dev/null
ls ~/.claude/skills/

# 3. Search GitHub (via WebSearch)
# Plugins: site:github.com "claude-code" plugin "<keyword>"
# Agents:  site:github.com "claude-code" agent "<keyword>"
# Also try: rohitg00/awesome-claude-code-toolkit, VoltAgent/awesome-claude-code-subagents
```

Show the top 3 candidates with: name, type (plugin/agent), description, install path.

---

## Reference

Full plugin catalog: `plugin-catalog.md` (co-located with this skill).

Check current state:
```bash
# Enabled plugins
cat ~/.claude/settings.json | python3 -c "import json,sys; s=json.load(sys.stdin); print(json.dumps(s.get('enabledPlugins',{}), indent=2))"

# Installed plugins
cat ~/.claude/plugins/installed_plugins.json | python3 -c "import json,sys; p=json.load(sys.stdin); [print(k) for k in p]"

# Installed agents
ls ~/.claude/agents/ .claude/agents/ 2>/dev/null
```
