---
name: scalev-apps
description: Build apps, configure recurring scheduled jobs, test locally and deploy apps on Scalev Apps with the Scalev CLI. Use when a folder has a scalev.json file, when the user mentions Scalev Apps, Apps AI, or a Scalev Preview, or when you need to deploy to Preview, share a Preview link, or prepare a Production release on Scalev.
---

# Scalev Apps

Scalev Apps hosts a static site, or a Worker app with a SQLite database, for a Scalev business. Each project has one Preview, where the user tries changes, and Production, which their customers use. Apps AI, the editor in the Scalev dashboard, commits to the same Git history you work in.

The Scalev CLI installs this skill and replaces it when the CLI is updated, so don't edit it. Run `scalev skill install` to refresh it.

## Set up the project

1. Check the CLI with `scalev --version`. It needs version 0.8.0 or newer and Node.js 22 or newer. Update it with `npm install -g @scalev/cli@latest`.
2. Check sign-in with `scalev whoami`. If it fails, ask the user for the login command on the project page, `scalev login --business BUSINESS_ID`. It opens a browser, so ask the user to finish signing in.
3. Find the project. A linked folder has `project_id` in `scalev.json`. Otherwise, ask the user for the project ID, then:
   - To work on the project's existing source, including Apps AI's commits, run `scalev git clone --project PROJECT_ID` and work in the new folder.
   - For a new app, choose the stack first (see [Stack and hosting rules](references/hosting.md)). In an empty folder, run `scalev init --template static` for a browser-only app or `scalev init --template sqlite` for an app with server code, then `npm install` and `scalev link --project PROJECT_ID`.
   - For existing code, add a `scalev.json` file (see [CLI](references/cli.md#scalevjson)) and run `scalev link --project PROJECT_ID`.
4. If the folder is a Git repository with a remote, pull before you edit.

Run every command from the project folder.

## Build and deploy

1. Read [Stack and hosting rules](references/hosting.md) before you write code. Scalev changes some request headers, cookies, and caching, and Preview is private.
2. For server code, follow [Runtime](references/runtime.md): the `App` Durable Object or your own Durable Objects, SQLite, file storage, and secrets.
3. Run the app with `scalev dev`, at `http://localhost:8792` by default, and test it there. Local data stays in `.scalev/`.
4. Commit each finished change to Git. If the folder has the project's Git remote (`scalev`, or GitHub when the project is connected to it), push so Apps AI and the team get the change. A push changes Preview only when the project has **Deploy otomatis ke Preview** turned on.
5. When the user asks for a hosted Preview, run `scalev deploy --json` and reply with the link as `[Open Preview](PREVIEW_URL)`. While a deployment is in progress, Preview answers HTTP 503 with "Application update in progress". Preview is private. The user opens it with **Buka Preview** on the project page, or you run `scalev preview open` to open it in their browser. To check pages and API routes yourself, run `scalev preview fetch PATH`; for scripts and test runners, see [Open Preview](references/cli.md#open-preview). These commands use your Scalev login, so never ask the user for an access code. To check a deployment, use `scalev health --env preview --json` and `scalev logs --env preview`.

For hosting costs, usage estimates, or a suspended app, read [Hosting and Volt](references/billing.md). Check the project's combined Preview and Production usage before recommending frequent background work. Hosting above the included amounts uses Volt.

For recurring work, read [Scheduled jobs](references/schedules.md) before changing the app. Explain the projected hosting usage and any external effects before a deploy or an automatic Preview push. Use CLI 0.9.0 or later for schedules.

## Rules

- Never publish, roll back, or take Production offline unless the user asks for that action. Then publish the Preview build they reviewed with `scalev publish --deployment DEPLOYMENT_ID`.
- Never put API keys, tokens, or other credentials in code, files, Git, or chat. Read them from `this.env.NAME` in server code, tell the user each name, and let them enter the values under **Settings → Secrets** on the project page or with `scalev secrets set NAME`.
- Keep `.scalev/`, local databases, and `.env` files out of Git.
- Use URLs relative to `document.baseURI` for browser requests and links, so one build works on Preview, the Scalev address, and a custom domain.
- To deploy from GitHub Actions, follow [GitHub Actions](references/github-actions.md). Don't add a workflow that deploys on every push.

Use the server-side EMAIL binding for transactional email. See [hosting](references/hosting.md) for verification, Preview and event handling.

## More

- [CLI commands](references/cli.md): `scalev.json`, deploy output, monitoring and logs, files, secrets, Git, and calling Preview with curl.
- Scalev's developer docs list every guide at https://dev.scalev.com/llms.txt.
- The Scalev MCP server at `https://mcp.scalev.com/mcp` can report Preview links and deployment status. It signs in separately from the CLI and can't read local files.
