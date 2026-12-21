# Deploy from GitHub Actions

Set this up only when the user asks, after the first Preview works. Both workflows run only when someone starts them from the Actions tab. Before connecting a GitHub repository, switch any push-triggered deployment workflow to a manual trigger. To update Preview on every commit, the user can turn on **Deploy otomatis ke Preview** on the app page instead.

1. Commit `scalev.json`, `package.json`, and the lockfile. Check that the build command and the `assets` folder in `scalev.json` are right, because CI runs the same build.
2. Ask the user to create a restricted API key. In **Settings → Developers → API Keys**, choose **Create API Key**. Enter an **API Key Name**, set **Key Type** to **Restricted**, select `hosted_app:read` and `hosted_app:deploy` under **Scopes**, then choose **Create**. Copy the value while it is visible. This CI key works for every app in the business based on its own scopes. Keep it separate from the app's runtime key.
3. Ask the user to save the key as a repository secret named `SCALEV_API_KEY`, under **Settings → Secrets and variables → Actions → New repository secret** on GitHub. Keep the value out of chat and files.
4. Ask which workflow they want. Copy it from this skill's `assets` folder and replace `APP_ID` with the `app_id` from `scalev.json` (older folders use `project_id`):
   - **Manual Preview:** copy `assets/preview.yml` to `.github/workflows/scalev-preview.yml`. Each run builds the chosen branch and updates the app's one Preview.
   - **Manual Production:** copy `assets/production.yml` to `.github/workflows/scalev-production.yml`. Each run builds, deploys to Preview, and publishes that exact build. If any step fails, Production stays on the previous version.
5. Check the job summary for the Preview link. The Production workflow adds the public app link when available.

Both workflows share the app's deployment queue. Run them only on trusted branches in the repository. Protect `main` with checks and reviews. The key can be revoked or rotated in Scalev at any time.

## Deploying schedules

Use the latest CLI to include [scheduled jobs](schedules.md). A push can immediately activate Preview jobs. Estimate usage and select environments before pushing. Promote the exact verified Preview artifact to Production. Use `scalev.json` as the sole timer for merchant schedules.
