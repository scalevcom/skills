---
name: scalev-apps
description: Build apps, configure recurring scheduled jobs, test locally and deploy apps on Scalev Apps with the Scalev CLI. Use when a folder has a scalev.json file, when the user mentions Scalev Apps, Apps AI, or a Scalev Preview, or when you need to deploy to Preview, share a Preview link, or prepare a Production release on Scalev.
---

# Scalev Apps

Scalev Apps hosts a static site, or a Worker app with a SQLite database, for a Scalev business. Each app has one Preview, where the user tries changes, and Production, which their customers use. Apps AI, the editor in the Scalev dashboard, commits to the same Git history you work in.

Inside Apps AI, use the editor’s workspace tools and follow its instructions for saving and previewing changes. The terminal workflow below applies to local projects.

The Scalev CLI manages the local copy of this skill. Keep custom instructions separate and run `scalev skill update` to refresh installed skills.

If the app will [host its own MCP server](https://dev.scalev.com/docs/host-an-mcp-server) or sell skills to buyers, use the companion `scalev-apps-mcp` skill. Install it with `scalev skill install scalev-apps-mcp`. Buyers connect to the app's own endpoint.

## Connect to Scalev

For private data in the app owner's business, use the managed restricted key in `this.env.BUSINESS_API_KEY`. For other merchants, use an OAuth App with a grant per business. For public shopping, use the Storefront API. Read [Use the Scalev API in Apps](references/scalev-api.md) before implementing an integration.

## Set up the app

1. Check the CLI with `scalev --version`. Use Node.js 22 or newer. Install the latest CLI with `npm install -g @scalev/cli@latest`.
2. Check `app_id` in `scalev.json`. Keep existing links, including older `project_id` entries. Check sign-in with `scalev auth whoami` and keep its output private. For first setup, have the user run `scalev apps setup` in their terminal from the intended folder. If needed, they approve businesses in the browser, choose one by name if several are available, then select or create an app. Let the CLI resolve the IDs from their selections. For a signed-in user with an unlinked folder, use `scalev apps link`.
3. Match setup to the source. Skip steps the user already completed.
   - For existing Scalev source, including Apps AI commits, choose **Clone existing source with Git** in an empty folder.
   - For a new app, choose a starter in an empty folder (see [Stack and hosting rules](references/hosting.md)), then run `npm install`.
   - For existing local code, keep the files and configure the build in [scalev.json](references/cli.md#scalevjson). In automation use only a known target from the app or the user's prefilled commands. Confirm the selected business and app before making changes.
4. If the folder is a Git repository with a remote, pull before you edit.

Run every command from the app folder.

For the Apps AI editor workspace and its preview build, see [App file structure](references/app-file-structure.md).

## Build and deploy

1. Read [Stack and hosting rules](references/hosting.md) before you write code. Scalev changes some request headers, cookies, and caching, and Preview is private.
2. For server code, follow [Runtime](references/runtime.md): the `App` Durable Object or your own Durable Objects, SQLite, file storage, and secrets.
3. Run the app with `scalev apps dev`, at `http://localhost:8792` by default, and test it there. Local data stays in `.scalev/`.
4. Commit each finished change to Git. If the folder has the app's Git remote (`scalev`, or GitHub when the app is connected to it), push so Apps AI and the team get the change. A push changes Preview only when the app has **Deploy otomatis ke Preview** turned on.
5. When the user asks for a hosted Preview, run `scalev apps deploy --json` and reply with the link as `[Open Preview](PREVIEW_URL)`. While a deployment is in progress, Preview answers HTTP 503 with "Application update in progress". Preview is private. The user opens it with **Buka Preview** on the app page, or you run `scalev apps preview open` to open it in their browser. To check pages and API routes yourself, run `scalev apps preview fetch PATH`; for scripts and test runners, see [Open Preview](references/cli.md#open-preview). Use the CLI's authenticated session for Preview access. Keep access codes private. To check a deployment, use `scalev apps health --env preview --json` and `scalev apps logs --env preview`.

For hosting costs, usage estimates, or a suspended app, read [Hosting and Volt](references/billing.md). Check the app's combined Preview and Production usage before recommending frequent background work. Hosting above the included amounts uses Volt.

For recurring work, read [Scheduled jobs](references/schedules.md) before changing the app. Explain the projected hosting usage and any external effects before a deploy or an automatic Preview push.

## Rules

- Publish, roll back, or take Production offline only when the user explicitly requests that specific action. For publishing, promote only the Preview build they reviewed with `scalev apps publish --deployment DEPLOYMENT_ID`.
- Keep API keys, tokens, and other credentials out of code, files, Git, and chat. Read them from `this.env.NAME` in server code, tell the user each name, and let them enter the values under **Settings → Secrets** on the app page or with `scalev apps secrets set NAME`.
- Keep `.scalev/`, local databases, and `.env` files out of Git.
- Use URLs relative to `document.baseURI` for browser requests and links, so one build works on Preview, the Scalev address, and a custom domain.
- To deploy from GitHub Actions, follow [GitHub Actions](references/github-actions.md). Use only manually triggered deployment workflows.

Use the server-side EMAIL binding for transactional email. See [hosting](references/hosting.md) for verification, Preview and event handling.

## More

- [CLI commands](references/cli.md): `scalev.json`, deploy output, monitoring and logs, files, secrets, Git, and calling Preview with curl.
- Scalev's developer docs list every guide at https://dev.scalev.com/llms.txt.
- The Scalev MCP server at `https://mcp.scalev.com/mcp` can report Preview links and deployment status. It signs in separately from the CLI. Use the CLI for local files.
