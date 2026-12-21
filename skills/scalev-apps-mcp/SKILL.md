---
name: scalev-apps-mcp
description: Build, test and deploy an app’s own remote MCP server on Scalev Apps. Use for custom MCP tools, serving SKILL.md workflows, selling skill access to buyers, or debugging client OAuth. For connecting an assistant to Scalev’s business API, use the Scalev MCP connector instead.
---

# Host an MCP server on Scalev Apps

The app owns its endpoint, users and permissions. A seller builds the app in Apps AI or locally. A buyer connects an AI client to the app’s `/mcp` URL and can use the service without a Scalev account. Selecting this guide does not publish the business’s dashboard skills. Serve only content the seller intends to offer.

In Apps AI, use the workspace tools and follow the editor’s draft workflow. The Stockroom build script and CLI commands below require a local terminal. In Studio AI, keep page edits in the page workspace. The server needs a separate Scalev app.

## Choose the smallest useful interface

Start from the requested client, one real task, the data it needs and who may use it. Preserve the existing app and its login model.

- **Tools only.** Expose typed operations such as `calculate_restock`. Skip skill packaging if a tool description and input schema are sufficient.
- **Reusable instructions.** Use [the Stockroom example](references/stockroom.md) to serve a workflow, a supporting file and a working tool. It includes both native Skills and a fallback for clients that only call tools.
- **Private or paid access.** Read [buyer access](references/buyer-access.md) before implementing discovery or publishing. Decide which content a buyer can keep. Anything returned to a client can be copied. Keep proprietary calculations and private data in server code.

## Build the endpoint

1. Inspect the Worker entry, existing routes, configuration and lockfile. Follow the `scalev-apps` skill when available or the [Apps guide](https://dev.scalev.com/docs/build-an-app) for setup. Keep existing app IDs. A local experiment can run unlinked. To host it later, run `scalev apps setup` from the project folder. Choose the existing app or create one. A folder with source files skips the starter menu. Check `scalev auth` and `scalev apps get` privately before deploying.
2. Use a Worker-compatible [Streamable HTTP](https://modelcontextprotocol.io/specification/latest/basic/transports) SDK handler on a single path. A static page or a process listening on stdin cannot serve remote clients. Let the SDK negotiate the protocol. Keep per-request user context isolated. Use an App Durable Object and SQLite for state that must survive requests.
3. Validate browser origins when present. Allow native clients that omit Origin. Bound request sizes, input fields and output. Validate arguments on the server and keep read-only operations free of side effects. For writes, check permission and intent again at execution and make retries safe.
4. Keep the browser build separate from server-only files. If you also serve an HTML consent route, read the routing notes in [buyer access](references/buyer-access.md).
5. For skills, give each directory a matching `name` and a task-specific `description`. Validate bundles at build time. Serve only listed resources by exact URI. Never open a path supplied by a caller. Return the same authorized content through both interfaces.

## Prove it works

- **Local.** Check `scalev --version` and `scalev update --check`. Run `scalev apps dev`. Use the printed origin consistently. Connect an SDK client, list tools, call one with known inputs and verify the answer. Test invalid arguments, an unknown resource and a foreign browser origin. For skills, verify the Markdown and its reference with a Skills client and exercise the fallback with a tools-only client.
- **Private Preview.** When a deployment is requested, use `scalev apps deploy --json`. Test that exact build. A 401 with `X-Scalev-Preview: locked` comes from the Preview gate. For seller checks, open the browser UI with `scalev apps preview open` if one exists. [POST an MCP initialization request](references/stockroom.md#check-hosted-preview) to check the endpoint. Keep Preview credentials out of buyer setup. Production has a separate database and no Preview gate.
- **Production.** Publish only on explicit request with `scalev apps publish --deployment DEPLOYMENT_ID`. Use the returned URL and check `scalev apps health --env production`. For a protected app, start with a clean client, check an anonymous request fails, sign in as a buyer and test revocation. Never pass seller credentials to the buyer client.
- **Real assistant.** Ask the target AI client to accomplish the task. Inspect actual tool calls, resource reads and final results. Report separately what ran locally, what used a test identity or simulated payment, and what a real client verified. A browser running a fixed sequence proves the HTTP path only. Include the endpoint and supported client types in the handoff.

## Advanced implementation for sellers

For a paid catalog, per-client consent, private guided methods, a buyer portal or Storefront sign-in, read [Selling multiple skills](references/selling-skills.md). Use only the parts the seller needs. When products have separate permissions, check both current ownership and what this buyer approved for this connection on every operation.
