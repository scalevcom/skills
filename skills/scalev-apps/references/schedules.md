# Scheduled jobs

Declare recurring work in `scalev.json`. Keep object-specific reminders on the object's own alarm. Use a named function export on the configured Worker entry, even with an `App` class. For a daily Jakarta report that touches real accounts, choose Production only.

```json
{
  "version": 1,
  "worker": "src/worker.js",
  "schedules": [
    {
      "name": "daily-report",
      "handler": "dailyReport",
      "cron": "0 8 * * *",
      "timezone": "Asia/Jakarta",
      "environments": ["production"]
    }
  ]
}
```

```js
import { DurableObject } from "cloudflare:workers";

export class App extends DurableObject {
  record(date) {
    const sql = this.ctx.storage.sql;
    sql.exec("CREATE TABLE IF NOT EXISTS reports (day TEXT PRIMARY KEY)");
    sql.exec("INSERT OR IGNORE INTO reports (day) VALUES (?)", date);
  }

  async fetch() {
    return new Response("Report service");
  }
}

export async function dailyReport(event, env) {
  const date = new Intl.DateTimeFormat("en-CA", {
    timeZone: "Asia/Jakarta"
  }).format(new Date(event.scheduledTime));
  await env.APP.getByName("main").record(date);
}
```

The event includes `name`, `runId`, `scheduledTime` (UTC ISO string), `environment` and `trigger` (`scheduled` or `manual`). Use `env.FILES`, the target environment's secrets and `env.APP` or your declared object bindings. Use a business key like the report date for idempotent external effects. A fresh manual run gets a new run ID. Await all work. Keep job triggers private and credentials out of logs.

Use a unique name beginning with a letter and up to 64 letters, digits, underscores or hyphens. Use five cron fields and a valid IANA time zone (default UTC). Occurrences must be at least five minutes apart. Missing local times are skipped and repeated times run once. Maximum five schedules per environment. Both environments activate by default on deployment, including automatic Preview. Use test recipients in Preview. Contact real recipients only at the user's explicit request.

Estimate 30 days of runs × 4 requests × enabled environments before deployment. Every five minutes uses 34,560 requests per environment or 69,120 for both in 30 days. Each app includes 100,000 requests per UTC month across Preview and Production. Additional requests cost Volt and traffic continues. Failures and timeouts count as four requests each. Skips cost zero. Check [hosting and Volt](billing.md) for database and file usage.

Each automatic or manual job run can use up to 2 seconds of CPU time and 1,000 subrequests. The 60-second deadline includes network waits.

## Check and operate

Run locally first. Local storage is separate and local testing costs zero hosting requests. Automatic runs start only in hosted environments. Choose the hosted environment explicitly. These are individual commands. Only run mutations the user requested.

```sh
scalev apps schedules run daily-report --local
scalev apps schedules list --env preview
scalev apps schedules list --env production --json
scalev apps schedules pause daily-report --env production
scalev apps schedules run daily-report --env production --idempotency-key report-check-1
scalev apps schedules history daily-report --env production --json
scalev apps schedules resume daily-report --env production
```

In **Apps**, open your app’s **Schedule** tab, select the environment and find the Task. The Production-only example appears there after publishing. To control runs you need Apps Deploy access. Use **Pause** or **Resume** for automatic runs. **Run now** works once even when the Task is **Paused**. Use **Refresh** to check the latest status.

Reuse the same idempotency key for the same intent if the response is lost. Check **Riwayat 7 hari** before repeating uncertain work. For runs with a request ID, **Log server** opens the matching logs with `hosted_app:logs:read` access. Scalev skips missed or overlapping runs and invokes each handler at most once per occurrence. Pause survives a redeploy by name. Publishing or rolling back uses the exact build. Removal, unpublishing or archiving stops the corresponding schedules. A plan downgrade suspends runs but still allows reading and pausing.
