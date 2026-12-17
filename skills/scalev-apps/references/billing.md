# Apps hosting and Volt

Open **Apps → project → Billing** for the project's monthly usage and daily Volt charges. **Volt untuk Hosting** covers the running app. **Volt untuk AI** covers editing with Apps AI. Hosting applies to every project regardless of how its code was written.

## Estimate before deployment

Each project has its own allowances. Combine hosted Preview and Production within the same UTC calendar month. Each allowance applies only to that project.

| Meter | Included per project | What to check |
| --- | ---: | --- |
| Requests | 100,000 | Count individual requests, including static files, shared cache hits and WebSocket upgrades. Each email event handler invocation counts once. Scalev health probes are exempt. |
| Database writes | 100,000 rows | Estimate rows written across all Durable Objects, including background work. |
| Database time | 10 hours | Add up the time Durable Objects are awake. Several active objects can consume time simultaneously. |
| Database storage | 100 MB | Include all Durable Object databases. |
| File storage | 1 GB | Include both environments' `FILES` uploads. Exclude static build assets from file storage totals. |

For each [managed job](schedules.md), add four requests per dispatch, even for a failed or timed-out run. Skips and local tests use zero hosting requests. A five-minute job in both environments uses 69,120 requests in 30 days. With another 40,000 HTTP requests, 9,120 requests exceed the allowance. Explain this before deploying. Use the Billing tab for actual Volt charges.

## Read charges and troubleshoot

- Only usage above each allowance costs Volt. Request, write and time totals accumulate through the month. Storage uses each day's excess, prorated over the days in that month.
- Scalev rounds each project's cumulative monthly charge up to whole Volt and deducts only the increase. The business sees one combined debit for a day with a charge. The current day's usage can be missing until the next day.
- `scalev apps metrics --env production --range 24h` shows activity in one environment. A job appears there once per execution. Use **Billing** for the weighted total across both environments.
- Traffic continues above the free allowance. If the business balance stays negative for seven days, its apps can return HTTP 503 and scheduled jobs stop. Check **Billing** and `scalev apps health --env production` before recommending a redeploy. Top up to zero or above to resume. A suspended app keeps its data.

See [Apps hosting and Volt](https://dev.scalev.com/docs/apps-hosting-billing).
