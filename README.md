# Scalev agent skills

These [agent skills](https://agentskills.io) are available in Studio AI, Apps AI, the Scalev CLI, and Scalev MCP. You can also install them in Claude Code, Codex, Cursor, and other coding agents.

| Skill | What it covers |
| --- | --- |
| [scalev-apps](skills/scalev-apps/SKILL.md) | Building, running, and deploying [Scalev Apps](https://dev.scalev.com/docs/build-an-app) with the Scalev CLI |
| [scalev-apps-mcp](skills/scalev-apps-mcp/SKILL.md) | Host your own [MCP server on Scalev Apps](https://dev.scalev.com/docs/host-an-mcp-server), offer tools and sell skill access to buyers. Try the [runnable Stockroom example](skills/scalev-apps-mcp/references/stockroom.md). |
| [scalev-pages](skills/scalev-pages/SKILL.md) | Create and edit landing pages and checkout flows with the [CLI](skills/scalev-pages/references/cli.md) or MCP in **HTML Mode only**. Builder mode is deprecated. |
| [scalev-draft-content](skills/scalev-draft-content/SKILL.md) | Draft marketing and editorial copy in your brand voice. |
| [scalev-frontend-design](skills/scalev-frontend-design/SKILL.md) | Design and refine interfaces with a distinctive visual identity. |
| [scalev-frontend-design-landing-page](skills/scalev-frontend-design-landing-page/SKILL.md) | Design marketing and product landing pages around a clear call to action. |
| [scalev-frontend-design-saas](skills/scalev-frontend-design-saas/SKILL.md) | Design dashboards, settings, and data-heavy SaaS interfaces. |
| [scalev-impeccable](skills/scalev-impeccable/SKILL.md) | Audit and refine typography, layout, accessibility, copy, and responsive behavior. |

## Install

Start in the folder where you want to work. Run `scalev help` to see the command groups. Use `scalev help apps` or `scalev help pages` to explore one group.

| Goal | First command | Installed skill |
| --- | --- | --- |
| Create an app, clone source or link a folder | `scalev apps setup` | `scalev-apps` |
| Start a landing page or edit a checkout | `scalev pages setup` | `scalev-pages` |

Run these commands in an interactive terminal. They reuse your current session and business or prompt you to sign in and choose a business when needed. The **Apps** dashboard asks for a name only. The CLI offers app starters after you select or create an app in an empty folder. For an existing project, keep its files and review `scalev.json`.

For a checkout, `scalev pages setup` starts with the same local HTML files as a sales page. Choose the store and items before saving the first checkout draft. In the dashboard, start from **Landing Pages** for sales or **Checkout Flows** for checkout.

Use `scalev auth login` to request Apps and Pages together and choose a business without changing your files. Check `scalev auth` before making changes. See the [Scalev CLI guide](https://dev.scalev.com/docs/scalev-cli) for profiles, business switching and updates. Publishing is a separate step.

### With the Scalev CLI

Use the latest CLI with Node.js 22 or newer.

```sh
npm install -g @scalev/cli@latest
scalev skill list
scalev skill install scalev-apps
scalev skill install scalev-apps-mcp
scalev skill install scalev-pages
scalev skill install scalev-draft-content
scalev skill install --all
scalev skill update
```

Choose a skill by name or use `--all` to install every official skill. Run `scalev skill update` to refresh only the skills already installed. Add `--global` to install or update skills in your home directory. These commands read the public [scalevcom/skills](https://github.com/scalevcom/skills) repository and require no Scalev login.

Project installs go in `.claude/skills` and `.agents/skills` with a local `.gitignore`. Keep your own instructions in separate folders because installing or updating replaces the selected skill directories.

`scalev apps create`, `scalev apps init`, `scalev apps link` and `scalev apps git clone` automatically add the bundled `scalev-apps` skill. Run `scalev skill install` without a name for offline setup. Use `scalev skill update` to refresh installed skills from the public catalog independently of the executable. Setup and deploy preserve downloaded copies. The additional `scalev-apps-mcp` skill is available by name or with `--all`.

### As a Claude Code plugin

```text
/plugin marketplace add scalevcom/skills
/plugin install scalev-apps@scalev
/plugin install scalev-apps-mcp@scalev
/plugin install scalev-pages@scalev
/plugin install scalev-impeccable@scalev
```

Install the plugins you need. The included Scalev MCP connector signs in separately. Your own app serves buyers at its own URL.

### Other agents

```sh
npx skills add scalevcom/skills
```

Or copy the desired directory under `skills/` into your agent’s skills folder.

### Through Scalev MCP

Connect to `https://mcp.scalev.com/mcp`. Use `list_skills` for names and descriptions, `get_skill` for instructions and `get_skill_resource` for a listed reference or asset. Loading a skill does not grant permissions or publish changes.

### In Studio AI and Apps AI

The same official skills appear in Settings → Agent Skills. Choose which skills your business enables. An agent can load a relevant guide on demand, or you can select it in a conversation. Your own uploads remain private to your business. Existing conversations keep the versions they used.

## Feedback

This repository is published automatically from Scalev's codebase, so pull requests here are overwritten by the next release. Open an issue to report a problem or suggest a change.

## License

Scalev’s original material is available under the [MIT license](LICENSE). Adapted skills include their own notices and license terms in their `references/` directories.

The Scalev Apps skill includes [managed scheduled jobs](skills/scalev-apps/references/schedules.md), local testing and hosting usage guidance.
