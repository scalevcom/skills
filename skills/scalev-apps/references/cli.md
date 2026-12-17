# CLI commands

Run commands from the app folder. Add `--json` for structured output. Use `scalev apps --help` for commands. Use `scalev help apps deploy --json` to inspect the command syntax and API details. Run `scalev auth status --json` to check the account and business privately. For a different business, confirm the target and prefer a one-time `--business ID`. Switch a saved profile only when asked. Use `scalev update --check` to check for a new CLI and get permission before updating.

For hosting usage and Volt, see [Hosting and Volt](billing.md). Use `scalev apps metrics --env preview --range 24h` to inspect activity and **Apps → app → Billing** for the app's charges.

Use `scalev apps deployments get ID` and `scalev apps deployments diagnostics ID` for a specific operation. Confirm its target and get approval before `scalev apps deployments retry ID --yes`, which can affect Production. Use `--app APP_ID` outside a linked folder.

In a linked folder, `scalev apps artifacts upload` builds and uploads without deploying. To deploy a selected version to Preview, use `scalev apps deploy --artifact ID`, `scalev apps deploy --commit SHA` or `scalev apps deploy --head` for the default branch. Keep Production publishing separate.

Read `app.id` from `scalev apps get --json` and match it to `app_id` in the `apps` array from `scalev apps usage --json`.

## scalev.json

| Field | What it does |
| --- | --- |
| `version` | The file format. Use `1`. |
| `build` | The command that builds the app, such as `npm run build`. |
| `assets` | The folder the build writes static files to. Defaults to `dist`. |
| `worker` | Optional. The server entry file, which exports the `App` class. Leave it out for a static app. |
| `handler` | Optional. With `"worker"`, Scalev serves build files first and routes all other requests to the worker's default export. |
| `schedules` | Optional. Array of [scheduled jobs](schedules.md) with a name, handler export, cron and optional timezone and environments. |
| `durableObjects` | Optional. Your Durable Object classes, as binding name to exported class, such as `{ "ROOMS": "ChatRoom" }`. See [Runtime](runtime.md#your-own-durable-objects). |
| `compatibilityDate` | Optional. The Cloudflare Workers compatibility date. |
| `app_id`, `business`, `api` | Added by `scalev apps link`. The CLI also writes `project_id` for older versions. Both IDs identify the same app. |

Commit `scalev.json` so the team and CI deploy the same app. A deployment uploads at most 20 MiB and 5,000 files. It skips dotfiles, `node_modules`, `AGENTS.md`, and `CLAUDE.md`, and refuses symbolic links and `.sqlite`, `.db`, `.pem`, and `.key` files.

## Set up

For app deletion, direct the user to **Apps → Settings → Hapus app** in the dashboard. The user enters the verification code there. For recovery, choose **Sampah → Pulihkan** within 24 hours with a free app slot.

| Command | What it does |
| --- | --- |
| `scalev apps setup` | Start here. Sign in if needed, pick a business and choose an app by name or start a new one. The CLI installs this skill. |
| `scalev apps list` | Lists apps in the current business from any directory. Use `--json` to find IDs. |
| `scalev apps usage --month YYYY-MM` | Shows monthly hosting usage across apps. Omit the month for the current month. |
| `scalev apps get APP_ID` | Shows the app and recent deployments. |
| `scalev apps update APP_ID --name NAME --auto-preview false` | Changes one or both settings. Only enable automatic Preview deployment when asked. |
| `scalev apps versions APP_ID` | Lists commits and uploaded builds. Use `--limit` and `--cursor` to continue. |
| `scalev apps git info --app APP_ID` | Reads the Git source and sync status. |
| `scalev apps create` | Name a new app and choose how to start in an empty folder. |
| `scalev auth login` | Sign in and select a business. Existing app links stay intact. |
| `scalev apps link` | Choose or create an app using the saved business. An empty folder can start from a template or clone existing source. |
| `scalev auth whoami` | Shows who is signed in. |
| `scalev apps init --template static`, `--template sqlite` or `--template durable-objects` | Creates a starter app in an empty folder. `durable-objects` is a chat with one Durable Object per room. |
| `scalev apps link --app APP_ID` | For a known automation target after `scalev auth login --business BUSINESS_ID`. Connects the folder to an app and installs this skill. `scalev apps create --name "My app"` creates an app instead. |
| `scalev apps git clone --app APP_ID` | Clones the app's source into a new folder and installs this skill there. Add `--directory DIR` to choose the folder. |
| `scalev apps git remote add` | Adds the linked app as the `scalev` remote of an existing repository. Then run `git push -u scalev HEAD:main`. |
| `scalev skill list` | Lists the official skills available from Scalev. |
| `scalev skill install scalev-apps` | Downloads this skill. Use another name or `--all` for other skills. Omit the name to use the bundled Apps skill offline. |
| `scalev skill update` | Refreshes installed app skills. Add `--global` to install or update skills in your home directory. |

## Run and deploy

| Command | What it does |
| --- | --- |
| `scalev apps dev` | Runs the app locally, at `http://localhost:8792` by default. Change the port with `--port`. |
| `scalev apps deploy --json` | Builds on this computer, uploads the result, and updates Preview. The output has `deployment_id` and `preview_url`. |
| `scalev apps preview --json` | Shows the current Preview build and its URL. |
| `scalev apps health --env preview --json` | Checks that Preview, or Production with `--env production`, answers. |
| `scalev apps metrics --env production --range 24h --json` | Request metrics for that environment. `--range` is `1h`, `24h`, or `7d`. |
| `scalev apps logs --env preview` | Recent 5xx responses, exceptions, and console errors. Add `--follow` for a live stream, or filter with `--q`, `--severity`, and `--status`. Needs `scalev auth login --with-logs`. |
| `scalev apps logs --deployment DEPLOYMENT_ID` | Why a deployment failed. |

## Only when the user asks

| Command | What it does |
| --- | --- |
| `scalev apps publish --deployment DEPLOYMENT_ID` | Makes Production serve that Preview build. |
| `scalev apps deploy --publish --json` | Builds, deploys to Preview, then publishes the same build. |
| `scalev apps rollback --deployment DEPLOYMENT_ID` | Makes Production serve an earlier build. Data stays. |
| `scalev apps unpublish` | Takes Production offline. Preview keeps working. |

## Files

| Command | What it does |
| --- | --- |
| `scalev apps files upload ./cover.png --json` | Uploads a file to Preview storage. The output has its `key`, in the form `uploads/<sha256>/<file name>`. |
| `scalev apps files copy-to-production KEY --json` | Copies that file to Production storage. |

## Secrets

The `secrets` commands need `scalev auth login --with-secrets`. They prompt for values and hide what's typed, so ask the user to run `set` themselves.

| Command | What it does |
| --- | --- |
| `scalev apps secrets list --json` | Lists names and whether each environment has a value. |
| `scalev apps secrets set NAME --separate` | Creates a secret with a Preview value and a Production value. `--same` uses one value for both. |
| `scalev apps secrets set NAME --env preview` | Replaces one environment's value. |
| `scalev apps secrets delete NAME` | Deletes the secret from both environments. |

## Open Preview

Preview is private. These commands open it with your Scalev login, or with a `SCALEV_API_KEY` that has Apps Deploy access, so nobody types an access code.

| Command | What it does |
| --- | --- |
| `scalev apps preview open [PATH]` | Opens Preview in the user's browser with a link that works once, within 5 minutes. Use `--json` to print `login_url` for a test runner. |
| `scalev apps preview fetch PATH` | Formats JSON responses for the terminal and passes through other content. Use `--json` for automation and parse the `body` string for JSON APIs. The HTTP status goes to stderr in text mode. Supports `--method M`, `--data '…'` or `--data @FILE`, `--header "Name: value"`, `--include` and `--fail`. The CLI returns redirects directly. |
| `scalev apps preview token --json` | Prints a one-hour token and its header, `X-Scalev-Preview-Access`. |

Scripts can send the token with curl:

```sh
TOKEN=$(scalev apps preview token)
curl --fail -H "X-Scalev-Preview-Access: $TOKEN" "https://PREVIEW_HOST/api/notes"
```

A browser test runner such as Playwright signs in with the login link, then browses normally:

```js
const { login_url } = JSON.parse(execSync('scalev apps preview open / --json', { encoding: 'utf8' }));
await page.goto(login_url);
```

Set the header per request. A page-wide header sends the token to every site the page loads. Resetting the access code under **Bagikan Preview** on the app page revokes every link and token.

## Scheduled jobs

```sh
scalev apps schedules run daily-report --local
scalev apps schedules list --env preview
scalev apps schedules list --env production --json
scalev apps schedules pause daily-report --env production
scalev apps schedules run daily-report --env production --idempotency-key report-check-1
scalev apps schedules history daily-report --env production --json
scalev apps schedules resume daily-report --env production
```

Use `--page-size` and either `--next-cursor` or `--previous-cursor` for older or newer runs. See [Scheduled jobs](schedules.md) before running real tasks.
