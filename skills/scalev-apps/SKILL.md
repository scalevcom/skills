---
name: scalev-apps
description: Build apps, configure recurring scheduled jobs, test locally and deploy apps on Scalev Apps with the Scalev CLI. Use when a folder has a scalev.json file, when the user mentions Scalev Apps, Apps AI, or a Scalev Preview, or when you need to deploy to Preview, share a Preview link, or prepare a Production release on Scalev.
---

# Scalev Apps

Scalev Apps hosts static sites and Worker apps. Use a Durable Object when the app needs persistent SQLite storage. Each app has a private hosted Preview and a public Production deployment. Apps AI works on a separate editor draft and commits to the same Git history as local developers.

Inside Apps AI, follow the [editor workspace guide](references/app-file-structure.md). Use the editor’s tools for files and draft builds. Run terminal steps only in a local project. In Studio AI, work on the page in the current workspace and explain when a separate app is needed.

## Set up the app

Reuse the intended app. Creating one from either the dashboard or the CLI uses an app slot.

- **Dashboard.** Open **Apps → Buat app**, enter **Nama app** and choose **Buat app**. The form asks only for a name. Open an existing app directly. Choose **Buka Apps AI** to describe what to build, including any SQLite storage. When a hosted test is requested, on the **App** tab use **Buat Preview** for the first build or **Perbarui Preview** for newer source, then **Buka Preview** when ready.
- **CLI.** Use Node.js 22 or newer. Check `scalev --version` and `scalev update --check`. Install with `npm install -g @scalev/cli@latest` if needed. Inspect `scalev auth` privately, check `app_id` (or legacy `project_id`) in `scalev.json` and confirm an existing link with `scalev apps get`. Run commands from the app folder.

For an unlinked folder, run `scalev apps setup` in an interactive terminal. Sign in through the browser if prompted. Confirm the business and choose the existing app by name, or choose **Create a new app** if needed.

- **Empty folder.** The terminal offers **Static website**, **Server with SQLite**, **Real-time app with Durable Objects** and **Link this folder only**. Run `npm install` after generating a starter. For existing Scalev source, choose **Clone existing source with Git** instead to keep Apps AI commits.
- **Existing files.** Even a hidden `.git` directory skips the starter menu. Keep the files and review [build settings](references/cli.md#scalevjson). Use `scalev apps link` to change an existing link only when requested.
- **Automation.** Use [explicit targets](references/cli.md#set-up) and a known business. Guided setup needs an interactive terminal. Keep local changes intact when syncing with Git.

## Build and deploy

1. Read [Stack and hosting rules](references/hosting.md) before you write code. Scalev changes some request headers, cookies, and caching, and Preview is private.
2. For server code, follow [Runtime](references/runtime.md): the `App` Durable Object or your own Durable Objects, SQLite, file storage, and secrets.
3. For local development, run `scalev apps dev`, at `http://localhost:8792` by default, and test it there. Local data stays in `.scalev/`.
4. A CLI deploy uploads a build. To share source with Apps AI, use Git. When authorized to push, use the `scalev` remote or the connected GitHub repository. Check **Deploy otomatis ke Preview** first. A push to the default branch can deploy Preview and start scheduled jobs.
5. When the user asks for a hosted Preview, run `scalev apps deploy --json` and reply with the link as `[Open Preview](PREVIEW_URL)`. While a deployment is in progress, Preview answers HTTP 503 with "Application update in progress". Preview is private. The user opens it with **Buka Preview** on the app page, or you run `scalev apps preview open` to open it in their browser. To check pages and API routes yourself, run `scalev apps preview fetch PATH`; for scripts and test runners, see [Open Preview](references/cli.md#open-preview). Use the CLI's authenticated session for Preview access. Keep access codes private. Check reachability with `scalev apps health --env preview --json`. For errors, use `scalev apps logs --env preview` with [logs access](references/cli.md#run-and-deploy).

For hosting costs, usage estimates, or a suspended app, read [Hosting and Volt](references/billing.md). Check the app's combined Preview and Production usage before recommending frequent background work. Hosting above the included amounts uses Volt.

## Rules

- Publish, roll back, or take Production offline only when the user explicitly requests that specific action. For publishing, promote only the Preview build they reviewed with `scalev apps publish --deployment DEPLOYMENT_ID`.
- Keep API keys, tokens, and other credentials out of code, files, Git, and chat. Read `env.NAME` in Worker handlers or `this.env.NAME` inside `App`. Give the user the names to enter on the app’s **App → Secrets → Tambah secret** form or through the [CLI’s hidden prompts](references/cli.md#secrets).
- Keep `.scalev/`, local databases, and `.env` files out of Git.
- Use URLs relative to `document.baseURI` for browser requests and links, so one build works on Preview, the Scalev address, and a custom domain.
- To deploy from GitHub Actions, follow [GitHub Actions](references/github-actions.md). Use only manually triggered deployment workflows.

## App features

- For the owner’s private business data, use the managed restricted key in `env.BUSINESS_API_KEY` in a Worker or `this.env.BUSINESS_API_KEY` inside `App`. For other merchants, use an OAuth App and check the selected business against the grant. For public shopping, use the Storefront API. Read [Use the Scalev API in Apps](references/scalev-api.md) before implementing an integration.
- For sensitive OAuth operations such as order or customer downloads, follow [Sensitive actions](references/sensitive-actions.md). Use an interactive member session, check each request and open Scalev Auth only when required. Only the user can change verification in Auth.
- For an app that generates text, images, video or speech, read [AI generation](references/ai-generation.md). Choose the model in each server call. For artwork requested in Apps AI, follow the [editor approval flow](references/hosting.md#dashboard-and-editor).
- For recurring work, read [Scheduled jobs](references/schedules.md). Explain usage and external effects before a deploy or automatic Preview push.
- Use the server-side `EMAIL` binding for transactional email. See [hosting](references/hosting.md) for verification, Preview and event handling.
- For local projects, see [CLI commands](references/cli.md) and use `scalev skill update` to refresh installed skills. The Scalev MCP connector at `https://mcp.scalev.com/mcp` signs in separately and can report Preview links and deployment status.

## Cookbooks

- For a database-backed app, see [Build a CRUD app](https://dev.scalev.com/docs/build-a-crud-app). For a live data integration, see [Order dashboard](https://dev.scalev.com/docs/order-dashboard).
- To turn a buyer's photo into a private clip, follow [Generate a product video](https://dev.scalev.com/docs/generate-a-product-video).
- To [host an MCP server](https://dev.scalev.com/docs/host-an-mcp-server) or [sell skills](https://dev.scalev.com/docs/sell-mcp-skills), use the companion `scalev-apps-mcp` skill. If the business has enabled it, select it in the conversation. For a local project, run `scalev skill install scalev-apps-mcp`. Buyers connect to the app’s own endpoint.
