# Scalev agent skills

[Agent skills](https://agentskills.io) that teach Claude Code, Codex, Cursor, and other coding agents how to build on Scalev.

| Skill | What it covers |
| --- | --- |
| [scalev-apps](skills/scalev-apps/SKILL.md) | Building, running, and deploying [Scalev Apps](https://dev.scalev.com/docs/build-an-app) with the Scalev CLI |
| [scalev-landing-pages](skills/scalev-landing-pages/SKILL.md) | Create and edit landing pages and checkout flows in **HTML Mode only**. Builder mode is deprecated. |

## Install

### With the Scalev CLI (Apps only)

Scalev CLI 0.7.0 or later installs `scalev-apps` into a project when you run `scalev init`, `scalev link`, or `scalev git clone`. It writes the skill to `.claude/skills/scalev-apps` for Claude Code and `.agents/skills/scalev-apps` for Codex, Cursor, and other agents, and replaces it when you update the CLI.

```sh
npm install -g @scalev/cli@latest
scalev skill install            # this project
scalev skill install --global   # every project on this computer
```

### As a Claude Code plugin

```text
/plugin marketplace add scalevcom/skills
/plugin install scalev-apps@scalev
/plugin install scalev-landing-pages@scalev
```

Install either plugin or both. Each adds the Scalev MCP server, which signs in separately.

### Other agents

```sh
npx skills add scalevcom/skills
```

Or copy the desired directory under `skills/` into your agent’s skills folder.

### Through Scalev MCP

Connect to `https://mcp.scalev.com/mcp`. Use `list_skills` for names and descriptions, `get_skill` for instructions and `get_skill_resource` for a listed reference or asset. Loading a skill does not grant permissions or publish changes.

## Feedback

This repository is published automatically from Scalev's codebase, so pull requests here are overwritten by the next release. Open an issue to report a problem or suggest a change.

## License

MIT. See [LICENSE](LICENSE).

The Scalev Apps skill includes [managed scheduled jobs](skills/scalev-apps/references/schedules.md), local testing and hosting usage guidance.
