## Choose the stack

For an existing project, keep its framework if it can produce browser-ready assets. Follow the user's choice of a compatible stack.

For a new interactive app, default to React. When a frontend build step is available, use React, TypeScript, and Vite. For a simple form, calculator, or content page with little UI state, use plain HTML, CSS, and JavaScript.

A browser-only app can be served entirely as static assets. For shared data, authenticated actions, or private API keys, use a Worker with a named `App` class that extends `DurableObject`, or your own Durable Object classes when data splits naturally by room, document or customer (see [Runtime](runtime.md#your-own-durable-objects)). Handle API requests in its `fetch` method, keep persistent records in `this.ctx.storage.sql`, and read server-side secrets from `this.env.KEY_NAME`. Authenticate actions that access private data or spend API credit.

Scalev doesn't provide an AI binding, so `this.env.AI` is undefined in the Apps AI draft, on Preview, and on Production. For AI features, call a model provider's API from `App` with the provider's API key in a secret, and authenticate or rate-limit the routes that call it. Secrets reach only Preview and Production, so test these features there. When a provider call fails, return an error status with a useful message and show it in the app; never substitute canned or sample output.

When integrating a Scalev feature or API, find and read its guide in https://dev.scalev.com/llms.txt before implementing it. Use live store data and surface setup or loading errors instead of substituting sample products.

## Fast first render

- For public pages, aim for readable content within a second on a good connection. Include the headline and initial content in the HTML when possible. Inline minimal critical CSS and theme setup if the site's security policy allows. Defer nonessential scripts.
- Avoid CSS `@import` for remote fonts. Use system fallbacks and bundle licensed WOFF2 fonts as static assets with `font-display: swap`. Preload only essential fonts with `crossorigin`. Load any external font stylesheet without blocking rendering.
- Use responsive images with explicit dimensions. Load the hero image eagerly and lazy-load images below the fold.
- To diagnose slowness, test cold mobile and desktop loads. Compare TTFB, FCP and LCP in the browser waterfall to separate server and network delays from render blockers. Label simulated timings.

## Hosting rules

Scalev serves each app on its own hostname. These rules apply on Preview and Production unless a rule says otherwise:

- Visitor details: read the visitor's IP address from the `cf-connecting-ip` request header and their location from `request.cf`, such as `request.cf.country` and `request.cf.city`. A location field can be missing. Use them for rate limits, abuse checks, and choosing a language or currency. Scalev removes `x-forwarded-*`, `forwarded`, `true-client-ip`, and the other `cf-*` request headers. Read the hostname and path from the request URL.
- Cookies: set and read cookies in server code. Scalev drops the `Domain` attribute and prefixes cookie names in the browser, so browser JavaScript can't read server cookies by their original names. Cookies set by browser JavaScript, such as Meta's `_fbp` and `_fbc`, never reach server code; send values the server needs in the request body. To delete a cookie, set it again with `Max-Age=0`.
- Caching: Scalev sets `Cache-Control` on every response and replaces the app's value. Static files from the build get `public, max-age=0, must-revalidate` unless the request carries the app's cookies or an `Authorization` header. On Production, an image, audio, video, font, stylesheet, script, or PDF that server code serves, such as an upload from `FILES`, can stay in the visitor's browser: return `Cache-Control: public, max-age=N` (or `private, max-age=N`) and an `ETag`, and Scalev sends `private, max-age=N`, at most one day. This works only when the request has no app cookies or `Authorization` header and the response sets no cookie and varies only by `Accept-Encoding`. With `public` (or `s-maxage=N`), Scalev may also keep the file in its shared cache for up to an hour and answer later visitors without running the app, for files up to 10 MB. Publishing, rolling back or unpublishing starts a fresh shared cache, but a deleted or replaced file can keep loading for up to an hour, so serve a changed file under a new key or URL. Send `private, max-age=N` for a file only the browser may keep. HTML pages, JSON, other API responses, and responses that set cookies get `private, no-store`.
- Caching checks: return the file's real `Content-Type` (for `FILES`, `object.httpMetadata.contentType`); `application/octet-stream` or no type gets `private, no-store`. Any cookie the app set turns off both caches for that request, so give sign-in and session cookies a `Path` that leaves out file URLs, such as `Path=/admin`. To verify on Production, GET the file twice and read `Server-Timing`: `scalev-cache;desc=store`, then `desc=hit`. `miss` means the response didn't qualify; `bypass` means the request carried an app cookie, `Authorization` or `Range`, or wasn't GET or HEAD. HEAD (`curl -I`) never stores a file, and each Cloudflare location keeps its own copy.
- For an image served by code, check two anonymous GETs per hostname. In Server-Timing, look for scalev-cache moving from store to hit. Inspect scalev-cache-reason on a miss or bypass. The browser's private policy alone cannot tell you whether the shared cache served the response. Never mark personalized or restricted files public.
- Scalev removes `Clear-Site-Data`, `Strict-Transport-Security`, `Alt-Svc`, `Report-To`, `Reporting-Endpoints`, `NEL`, `Service-Worker-Allowed`, and CDN cache headers from responses.
- Don't register a service worker. Scalev blocks it, so offline-capable PWAs don't work.
- Preview only: Preview is private. Scalev checks access before any request reaches the app, including static files and API calls. A request without access gets HTTP 401 with `X-Scalev-Preview: locked` and Scalev's access page, so that 401 doesn't mean the app is broken; check the deployment status instead of changing code. With the Scalev CLI, open Preview with `scalev preview open` or call it with `scalev preview fetch PATH`. Browser access lasts one hour, after which `fetch` calls from an open page get the same 401. Webhooks and other server-to-server requests can't reach Preview; point them at Production. Every Preview response gets `private, no-store`. Scalev removes the `preview_code` query parameter and the `X-Scalev-Preview-Access` request header before the app runs, so don't use those names.
- Don't serve anything at `/.scalev/ready` or `/.scalev/preview-unlock`. Scalev uses these paths for deployment checks and Preview access.
- Each request can use up to 50 ms of CPU time and 50 subrequests, such as `fetch` calls. Waiting on the network doesn't count as CPU time.

## Recurring work

Use managed schedules in `scalev.json` for recurring work. Export a named async function from the Worker entry. Reserve `/.scalev/schedule` for internal dispatch. A job has no browser or public URL dependency. Deploying or automatically updating Preview activates new jobs by default. Prefer Production only for customer contact, payments and other external changes. Explain the 30-day estimate before deploying. Each dispatch uses four requests, including failures. Every five minutes in both environments uses 69,120 requests in 30 days. See [Scheduled jobs](schedules.md).

## Hosting and Volt

Each project combines hosted Preview and Production. Every UTC month includes 100,000 requests, 100,000 database rows written and 10 hours of active Durable Object time. Storage includes 100 MB of database data and 1 GB of uploaded files, assessed daily. Excess usage costs Volt daily. Crossing the allowance keeps the app online. A business balance that stays negative for seven days can suspend all its apps (HTTP 503). Check the project's **Billing** tab. [Billing details](https://dev.scalev.com/docs/apps-hosting-billing).

## Send transactional email

Use the server-side `EMAIL` binding in a Worker fetch handler, in a scheduled handler, or as `this.env.EMAIL` during the main App Durable Object's fetch. Scalev supplies the business, project and environment. Never put provider credentials in project secrets. Authenticate the initiating user, check the recipient belongs to the action and rate-limit public forms. Keep the same idempotency key when retrying the same request.

```js
const receipt = await env.EMAIL.send({
  to: booking.email,
  subject: "Booking confirmed",
  text: "Your booking is confirmed.",
  idempotencyKey: "booking-confirmed-" + booking.id
})
```

Render your own HTML. Supply `html`, `text` or both. Optional fields are `replyTo`, `from` and `scheduledAt` (a future ISO timestamp within seven days in Production). Send to one recipient at a time. Save the returned `id` to connect subsequent delivery events. A queued message can still bounce.

- Local development simulates acceptance without external delivery. Hosted Preview and the editor capture messages in **Apps → your project → Email → Preview** for 24 hours. No provider receives them and they cost nothing. Omit scheduling in Preview.
- Production sends real mail. Omit `from` to use `noreply@send.scalev.app`, limited to 25 real recipients per business per UTC day across all projects and API keys. Each real recipient uses one available SES credit or 4 Volt, unless billing is exempt.
- To use `Bookings <hello@mail.example.org>`, add and verify `mail.example.org` in **Apps → your project → Email**. The same identity works across Mailev and every Apps project in the business. The verified sender allowance starts at 1,000 recipients per business per UTC day.
- Use `delivered@scalev.test`, `bounced@scalev.test` and `complained@scalev.test` for free simulations. Inspect the timeline in logs. Simulations leave suppression lists unchanged and do not trigger real callbacks.

Export a named handler from your main server module to receive your own project's Production events. Acknowledge duplicate event IDs without repeating side effects. Use `event.data.id` for the email ID.

```js
export async function onEmailEvent(event, env) {
  if (event.type === "email.bounced") {
    await flagFailedDelivery(env, event.data.id, event.id)
  }
}
```

The handler receives events only for the project and environment that sent the email. Each invocation counts as one hosting request. Your business can also subscribe to email events through regular webhooks. Never use email opens as proof of identity.

In Apps AI, use `email_status` to check sender availability and `send_test_email` to deliver a sample to the private Preview inbox. Never use customer data for an example.
