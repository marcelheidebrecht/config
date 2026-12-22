# AI agent setup

Global instructions shared by Claude Code and Codex, plus the list of skills
and tools in use.

| Repo path | Live location | Read by |
| --- | --- | --- |
| `AGENTS.md` | `~/.agents/AGENTS.md` | Claude Code via `~/.claude/CLAUDE.md` (`@~/.agents/AGENTS.md`), Codex via symlink `~/.codex/AGENTS.md` |
| `~/.agents/AGENTS.local.md` (untracked) | same | Both, via the `@` import line in `AGENTS.md` |

## Skills

Installed in `~/.agents/skills/<name>/` (Codex reads them directly, Claude Code
via symlinks in `~/.claude/skills/`). Upstream sources come
from `~/.agents/.skill-lock.json`.

| Skill | Source |
| --- | --- |
| **humanizer** | `blader/humanizer` |
| **frontend-design** | `anthropics/skills` |
| **playwright-cli** | ships with npm `@playwright/cli` |

## Tools

- Context7: MCP server (Claude Code user scope)
- Playwright CLI: `playwright-cli` (npm global) plus the skill above

## Plugins

- Security Guidance: `security-guidance@claude-plugins-official`
- Claude Security: `claude-security@claude-plugins-official`
