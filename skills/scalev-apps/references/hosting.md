## Choose the stack

For an existing app, keep its framework if it can produce browser-ready assets. Follow the user's choice of a compatible stack.

For a new interactive app, default to React. When a frontend build step is available, use React, TypeScript, and Vite. For a simple form, calculator, or content page with little UI state, use plain HTML, CSS, and JavaScript.

A browser-only app can be served entirely as static assets. For shared data, authenticated actions, or private API keys, use a Worker. For shared state, use a named `App` class that extends `DurableObject` or your own Durable Object classes when data splits naturally by room, document or customer (see [Runtime](runtime.md#your-own-durable-objects)). SQLite comes with each Durable Object. Use `this.ctx.storage.sql` for records. On the app’s **App** tab, add credentials under **Secrets → Tambah secret**. Read `this.env.KEY_NAME` in an object or `env.KEY_NAME` in a Worker handler. Authenticate actions that access private data or spend API credit.

## Dashboard and editor

In **Apps**, **Buat app** asks for **Nama app**. Choose **Buka Apps AI** on the app page to describe the project. The editor builds a private draft. A commit can also trigger a hosted build if **Deploy otomatis ke Preview** is on. Check the hosted version before sharing it. Use **Buat Preview** for the first build or **Perbarui Preview** for changed source on the **App** tab. Publish only when explicitly requested.

For artwork in Apps AI, call `propose_images` with one to four descriptions and any Preview reference keys. Ask the merchant to review the maximum Volt charge in **Gambar** and end the turn for confirmation. Reuse the approved Preview file through `FILES`. The merchant copies it to Production explicitly.

## Connect to Scalev

For the app owner's private business data, open **App → Secrets → Hubungkan Scalev API** on the dashboard. Ask for the minimum scopes and read `BUSINESS_API_KEY` through the server binding. Preview and Production share live business data. For other merchants, register an OAuth App under **Settings → Developers → OAuth Apps**. The provider business needs an email. Use a callback on a domain you control. Scalev rejects `scalev.app` and `myscalev.com` hosts and their subdomains for merchant OAuth callbacks. For background OAuth, validate each selected business against `/v3/me` and keep tokens per grant on the server. Check the viewer's access before returning private data. For a public catalog or checkout use the Storefront API. Read https://dev.scalev.com/docs/use-the-scalev-api-in-apps for the private integration examples.

For [sensitive actions](sensitive-actions.md) such as OAuth order and customer exports, use interactive sign-in. Check each exact request with `POST /v3/delegated/approval`. Submit directly only on `required: false`. Otherwise require a valid ticket and complete the Auth popup before submitting with `X-Scalev-Approval`. Stop on error or cancellation. Only the user can change verification in Auth. Read https://dev.scalev.com/docs/approve-sensitive-actions before implementing this flow.

When integrating a Scalev feature or API, find and read its guide in https://dev.scalev.com/llms.txt before implementing it. Show only products from the live store. Surface setup or loading errors directly.

## Generate content with AI

When the app generates text, images, video or speech, use `env.AI` in a Worker or `this.env.AI` in the main App during a request. Choose `model` per call. Check the buyer and budget, reuse one `idempotencyKey` per operation and handle `job.sample` before delivery. Read https://dev.scalev.com/docs/generate-with-ai for options, billing and callbacks.

## Fast first render

- For public pages, aim for readable content within a second on a good connection. Include the headline and initial content in the HTML when possible. Inline minimal critical CSS and theme setup if the site's security policy allows. Defer nonessential scripts.
- Use system fallbacks and bundle licensed WOFF2 fonts as static assets with `font-display: swap`. Preload only essential fonts with `crossorigin`. Load external font stylesheets asynchronously through `<link>`.
- Use responsive images with explicit dimensions. Load the hero image eagerly and lazy-load images below the fold.
- To diagnose slowness, test cold mobile and desktop loads. Compare TTFB, FCP and LCP in the browser waterfall to separate server and network delays from render blockers. Label simulated timings.

## Hosting rules

Scalev serves each app on its own hostname. These rules apply on Preview and Production unless a rule says otherwise:

- Visitor details: read the visitor's IP address from the `cf-connecting-ip` request header and their location from `request.cf`, such as `request.cf.country` and `request.cf.city`. A location field can be missing. Use them for rate limits, abuse checks, and choosing a language or currency. Scalev removes `x-forwarded-*`, `forwarded`, `true-client-ip`, and the other `cf-*` request headers. Read the hostname and path from the request URL.
- Cookies: set and read cookies in server code. Scalev removes the `Domain` attribute. Browser JavaScript sees server cookies only under their prefixed names. For browser-set cookies such as Meta's `_fbp` and `_fbc`, pass any values your server needs in the request body. To delete a cookie, set it again with `Max-Age=0`.
- Caching: Scalev sets `Cache-Control` on every response and replaces the app's value. Static files from the build get `public, max-age=0, must-revalidate` unless the request carries the app's cookies or an `Authorization` header. On Production, an image, audio, video, font, stylesheet, script, or PDF that server code serves, such as an upload from `FILES`, can stay in the visitor's browser: return `Cache-Control: public, max-age=N` (or `private, max-age=N`) and an `ETag`, and Scalev sends `private, max-age=N`, at most one day. Use anonymous requests (app cookies and the `Authorization` header both absent). Omit `Set-Cookie` from the response and limit `Vary` to `Accept-Encoding`. With `public` or `s-maxage=N`, Scalev can serve files up to 10 MB directly from the shared cache for up to an hour. Publishing, rolling back or unpublishing starts a fresh shared cache, but a deleted or replaced file can keep loading for up to an hour, so serve a changed file under a new key or URL. Send `private, max-age=N` for a file only the browser may keep. HTML pages, JSON, other API responses, and responses that set cookies get `private, no-store`.
- Caching checks: return the file's real `Content-Type` (for `FILES`, `object.httpMetadata.contentType`). A generic `application/octet-stream` or missing type gets `private, no-store`. Any cookie the app set turns off both caches for that request, so give sign-in and session cookies a `Path` that leaves out file URLs, such as `Path=/admin`. To verify on Production, GET the file twice and read `Server-Timing`: `scalev-cache;desc=store`, then `desc=hit`. `miss` means Scalev skipped storage. `bypass` indicates an app cookie, `Authorization`, `Range`, or a method other than GET or HEAD. Use GET to populate the cache and HEAD (`curl -I`) to read it. Each Cloudflare location keeps its own copy.
- For an image served by code, check two anonymous GETs per hostname. In Server-Timing, look for scalev-cache moving from store to hit. Inspect scalev-cache-reason on a miss or bypass. Check the shared cache separately from the browser's private policy. Keep personalized and restricted files private.
- Scalev removes `Clear-Site-Data`, `Strict-Transport-Security`, `Alt-Svc`, `Report-To`, `Reporting-Endpoints`, `NEL`, `Service-Worker-Allowed`, and CDN cache headers from responses.
- Build for online use. Scalev blocks service worker registration, including offline PWA support.
- Preview only: Preview is private. Scalev checks access before any request reaches the app, including static files and API calls. HTTP 401 with `X-Scalev-Preview: locked` and Scalev's access page means the caller needs Preview access. Check the deployment status before editing code. On the dashboard’s **App** tab, choose **Buka Preview** for a ready build. CLI users can run `scalev apps preview open` or `scalev apps preview fetch PATH` from their linked folder. Browser access lasts one hour, after which `fetch` calls from an open page get the same 401. Point webhooks and external server integrations at Production. Every Preview response gets `private, no-store`. Scalev removes the `preview_code` query parameter and the `X-Scalev-Preview-Access` request header before the app runs. Choose distinct names in your app.
- Reserve `/.scalev/ready` and `/.scalev/preview-unlock` for Scalev deployment checks and Preview access.
- Each hosted HTTP request can use up to 1 second of CPU time and 250 subrequests, such as `fetch` calls. CPU time measures active processing. Calls to your own Durable Objects are exempt from the subrequest limit.
- Each automatic or manual job run can use up to 2 seconds of CPU time and 1,000 subrequests. The 60-second deadline includes network waits.

## Recurring work

Use managed schedules in `scalev.json` for recurring work. Export a named async function from the Worker entry. Reserve `/.scalev/schedule` for internal dispatch. Scalev invokes the job directly in the Worker. Deploying or automatically updating Preview activates new jobs by default. Prefer Production only for customer contact, payments and other external changes. Explain the 30-day estimate before deploying. Each dispatch uses four requests, including failures. Every five minutes in both environments uses 69,120 requests in 30 days. See [Scheduled jobs](schedules.md).

## Hosting and Volt

Each app combines hosted Preview and Production. Every UTC month includes 100,000 requests, 100,000 database rows written and 10 hours of active Durable Object time. Storage includes 100 MB of database data and 1 GB of uploaded files, assessed daily. Excess usage costs Volt daily. Crossing the allowance keeps the app online. A business balance that stays negative for seven days can suspend all its apps (HTTP 503). Check the app's **Billing** tab. [Billing details](https://dev.scalev.com/docs/apps-hosting-billing).

## Send transactional email

Use the server-side `EMAIL` binding in a Worker fetch handler, in a scheduled handler, or as `this.env.EMAIL` during the main App Durable Object's fetch. Scalev supplies the business, app and environment. Scalev manages provider credentials. Keep them out of app secrets. Authenticate the initiating user, check the recipient belongs to the action and rate-limit public forms. Keep the same idempotency key when retrying the same request.

```js
const receipt = await env.EMAIL.send({
  to: booking.email,
  subject: "Booking confirmed",
  text: "Your booking is confirmed.",
  idempotencyKey: "booking-confirmed-" + booking.id
})
```

Render your own HTML. Supply `html`, `text` or both. Optional fields are `replyTo`, `from` and `scheduledAt` (a future ISO timestamp within seven days in Production). Send to one recipient at a time. Save the returned `id` to connect subsequent delivery events. A queued message can still bounce.

- Local development simulates delivery on your computer. Hosted Preview and the editor capture messages in **Apps → your app → Email → Preview** for 24 hours. Viewing the inbox requires `hosted_app:email:read`. Test messages stay inside Scalev and cost zero credits and zero Volt. Use immediate delivery in Preview.
- Production sends real mail. Omit `from` to use `noreply@send.scalev.app`, limited to 25 real recipients per business per UTC day across all apps and API keys. Each real recipient uses one available SES credit or 4 Volt, unless billing is exempt.
- To use `Bookings <hello@mail.example.org>`, open **Apps → your app → Email**. In **Domain pengirim**, choose **Tambah domain**, enter the sender name and domain, add the displayed CNAME records and choose **Periksa DNS**. Adding a domain requires permission to list and create sender identities and an available slot. The same identity works across Mailev and every app in the business. The verified sender allowance starts at 1,000 recipients per business per UTC day.
- Use `delivered@scalev.test`, `bounced@scalev.test` and `complained@scalev.test` for free simulations. Inspect the timeline in logs. Simulations keep suppression lists intact and isolate test events from Production callbacks.

Export a named handler from your main server module to receive your own app's Production events. Apply side effects once per event ID and acknowledge each duplicate. Use `event.data.id` for the email ID.

```js
export async function onEmailEvent(event, env) {
  if (event.type === "email.bounced") {
    await flagFailedDelivery(env, event.data.id, event.id)
  }
}
```

The handler receives events only for the app and environment that sent the email. Each invocation counts as one hosting request. Your business can also subscribe to email events through regular webhooks. Use an authenticated session to verify identity. Treat email opens as engagement signals only.

In Apps AI, use `email_status` to check sender availability and `send_test_email` to deliver a sample to the private Preview inbox. Use synthetic data only for examples.
