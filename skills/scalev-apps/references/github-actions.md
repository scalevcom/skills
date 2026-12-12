# Deploy from GitHub Actions

Set this up only when the user asks, after the first Preview works. Both workflows run when someone starts them from the Actions tab, never on push. Scalev refuses to connect a GitHub repository that has a workflow deploying on push. To update Preview on every commit, the user can turn on **Deploy otomatis ke Preview** on the project page instead.

1. Commit `scalev.json`, `package.json`, and the lockfile. Check that the build command and the `assets` folder in `scalev.json` are right, because CI runs the same build.
2. Ask the user to create a restricted API key. As the business owner, they open **Settings → Developers → API Keys** in Scalev, choose **Restricted Key**, and grant `hosted_app:read` and `hosted_app:deploy`. The key works for every app in the business.
3. Ask the user to save the key as a repository secret named `SCALEV_API_KEY`, under **Settings → Secrets and variables → Actions → New repository secret** on GitHub. Never ask for the key, and never write it to a file.
4. Ask which workflow they want. Copy it from this skill's `assets` folder and replace `PROJECT_ID` with the `project_id` from `scalev.json`:
   - **Manual Preview:** copy `assets/preview.yml` to `.github/workflows/scalev-preview.yml`. Each run builds the chosen branch and updates the project's one Preview.
   - **Manual Production:** copy `assets/production.yml` to `.github/workflows/scalev-production.yml`. Each run builds, deploys to Preview, and publishes that exact build. If any step fails, Production stays on the previous version.
5. After a run, the job summary has the Preview and Production links.

Both workflows share the project's deployment queue. They don't run for pull requests from forks. Tell the user to run them only on trusted branches and to protect `main` with checks and reviews. The key can be revoked or rotated in Scalev at any time.

## Deploying schedules

Use CLI 0.9.0 or newer to include [scheduled jobs](schedules.md). A push can immediately activate Preview jobs. Estimate usage and select environments before pushing. Promote the exact verified Preview artifact to Production. Keep merchant schedules in `scalev.json` and avoid adding a second timer in GitHub Actions.
