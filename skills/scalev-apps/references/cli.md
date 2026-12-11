# CLI commands

Run commands from the project folder. Add `--json` for structured output. `scalev --help` lists every command.

## scalev.json

| Field | What it does |
| --- | --- |
| `version` | The file format. Use `1`. |
| `build` | The command that builds the app, such as `npm run build`. |
| `assets` | The folder the build writes static files to. Defaults to `dist`. |
| `worker` | Optional. The server entry file, which exports the `App` class. Leave it out for a static app. |
| `compatibilityDate` | Optional. The Cloudflare Workers compatibility date. |
| `project_id`, `business`, `api` | Added by `scalev link`. |

Commit `scalev.json` so the team and CI deploy the same project. A deployment uploads at most 20 MiB and 5,000 files. It skips dotfiles, `node_modules`, `AGENTS.md`, and `CLAUDE.md`, and refuses symbolic links and `.sqlite`, `.db`, `.pem`, and `.key` files.

## Set up

| Command | What it does |
| --- | --- |
| `scalev login --business BUSINESS_ID` | Signs in through the browser. |
| `scalev whoami` | Shows who is signed in. |
| `scalev init --template static` or `--template sqlite` | Creates a starter app in an empty folder. |
| `scalev link --project PROJECT_ID` | Connects the folder to a project and installs this skill. `scalev link --name "My app"` creates a project instead. |
| `scalev git clone --project PROJECT_ID` | Clones the project's source into a new folder and installs this skill there. Add `--directory DIR` to choose the folder. |
| `scalev git remote add --project PROJECT_ID` | Adds the project as the `scalev` remote of an existing repository. Then run `git push -u scalev HEAD:main`. |
| `scalev skill install` | Installs or refreshes this skill in the project. Add `--global` to install it for every project. |

## Run and deploy

| Command | What it does |
| --- | --- |
| `scalev dev` | Runs the app locally, at `http://localhost:8792` by default. Change the port with `--port`. |
| `scalev deploy --json` | Builds on this computer, uploads the result, and updates Preview. The output has `deployment_id` and `preview_url`. |
| `scalev preview --json` | Shows the current Preview without rebuilding. |
| `scalev health --env preview --json` | Checks that Preview, or Production with `--env production`, answers. |
| `scalev metrics --env production --range 24h --json` | Request metrics for that environment. `--range` is `1h`, `24h`, or `7d`. |
| `scalev logs --env preview` | Recent 5xx responses, exceptions, and console errors. Add `--follow` for a live stream, or filter with `--q`, `--severity`, and `--status`. Needs `scalev login --with-logs --business BUSINESS_ID`. |
| `scalev logs --deployment DEPLOYMENT_ID` | Why a deployment failed. |

## Only when the user asks

| Command | What it does |
| --- | --- |
| `scalev publish --deployment DEPLOYMENT_ID` | Makes Production serve that Preview build. |
| `scalev deploy --publish --json` | Builds, deploys to Preview, then publishes the same build. |
| `scalev rollback --deployment DEPLOYMENT_ID` | Makes Production serve an earlier build. Data stays. |
| `scalev unpublish` | Takes Production offline. Preview keeps working. |

## Files

| Command | What it does |
| --- | --- |
| `scalev files upload ./cover.png --json` | Uploads a file to Preview storage. The output has its `key`, in the form `uploads/<sha256>/<file name>`. |
| `scalev files copy-to-production KEY --json` | Copies that file to Production storage. |

## Secrets

The `secrets` commands need `scalev login --with-secrets --business BUSINESS_ID`. They prompt for values and hide what's typed, so ask the user to run `set` themselves.

| Command | What it does |
| --- | --- |
| `scalev secrets list --json` | Lists names and whether each environment has a value. |
| `scalev secrets set NAME --separate` | Creates a secret with a Preview value and a Production value. `--same` uses one value for both. |
| `scalev secrets set NAME --env preview` | Replaces one environment's value. |
| `scalev secrets delete NAME` | Deletes the secret from both environments. |

## Call Preview with curl

Preview needs a session, so start one with the password first. Let the user type the password when `read` waits; it isn't shown or saved in the shell history.

```sh
APP_URL=https://PREVIEW_HOST
read -rs PREVIEW_PASSWORD
curl --silent --output /dev/null --cookie-jar preview.cookies \
  --get --data-urlencode "preview_password=$PREVIEW_PASSWORD" "$APP_URL/"
curl --fail --cookie preview.cookies "$APP_URL/api/notes"
rm preview.cookies
```

The session lasts one hour.
