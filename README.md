# Scalev skills for coding agents

[Agent skills](https://agentskills.io) that teach Claude Code, Codex, Cursor, and other coding agents how to build on Scalev.

| Skill | What it covers |
| --- | --- |
| [scalev-apps](skills/scalev-apps/SKILL.md) | Building, running, and deploying [Scalev Apps](https://dev.scalev.com/docs/build-an-app) with the Scalev CLI |

## Install

### With the Scalev CLI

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
```

The plugin also adds the Scalev MCP server, which signs in separately.

### Other agents

```sh
npx skills add scalevcom/skills
```

Or copy `skills/scalev-apps` into your agent's skills folder.

## Feedback

This repository is published automatically from Scalev's codebase, so pull requests here are overwritten by the next release. Open an issue to report a problem or suggest a change.

## License

MIT. See [LICENSE](LICENSE).

The Scalev Apps skill includes [managed scheduled jobs](skills/scalev-apps/references/schedules.md), local testing and hosting usage guidance.
