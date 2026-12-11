## Choose the stack

For an existing project, keep its framework if it can produce browser-ready assets. Follow the user's choice of a compatible stack.

For a new interactive app, default to React. When a frontend build step is available, use React, TypeScript, and Vite. For a simple form, calculator, or content page with little UI state, use plain HTML, CSS, and JavaScript.

A browser-only app can be served entirely as static assets. For shared data, authenticated actions, or private API keys, use a Worker with a named `App` class that extends `DurableObject`. Handle API requests in its `fetch` method, keep persistent records in `this.ctx.storage.sql`, and read server-side secrets from `this.env.KEY_NAME`. Authenticate actions that access private data or spend API credit.

Scalev doesn't provide an AI binding, so `this.env.AI` is undefined in the Apps AI draft, on Preview, and on Production. For AI features, call a model provider's API from `App` with the provider's API key in a secret, and authenticate or rate-limit the routes that call it. Secrets reach only Preview and Production, so test these features there. When a provider call fails, return an error status with a useful message and show it in the app; never substitute canned or sample output.

When integrating a Scalev feature or API, find and read its guide in https://dev.scalev.com/llms.txt before implementing it. Use live store data and surface setup or loading errors instead of substituting sample products.

## Hosting rules

Scalev serves each app on its own hostname. These rules apply on Preview and Production unless a rule says otherwise:

- Visitor details: read the visitor's IP address from the `cf-connecting-ip` request header and their location from `request.cf`, such as `request.cf.country` and `request.cf.city`. A location field can be missing. Use them for rate limits, abuse checks, and choosing a language or currency. Scalev removes `x-forwarded-*`, `forwarded`, `true-client-ip`, and the other `cf-*` request headers. Read the hostname and path from the request URL.
- Cookies: set and read cookies in server code. Scalev drops the `Domain` attribute and prefixes cookie names in the browser, so browser JavaScript can't read server cookies by their original names. Cookies set by browser JavaScript, such as Meta's `_fbp` and `_fbc`, never reach server code; send values the server needs in the request body. To delete a cookie, set it again with `Max-Age=0`.
- Caching: Scalev sets `Cache-Control` on every response and replaces the app's value. Static files from the build get `public, max-age=0, must-revalidate` unless the request carries the app's cookies or an `Authorization` header. On Production, an image, audio, video, font, stylesheet, script, or PDF that server code serves, such as an upload from `FILES`, can stay in the visitor's browser: return `Cache-Control: public, max-age=N` (or `private, max-age=N`) and an `ETag`, and Scalev sends `private, max-age=N`, at most one day. This works only when the request has no app cookies or `Authorization` header and the response sets no cookie and varies only by `Accept-Encoding`. Only the browser keeps the copy, never a shared cache. HTML pages, JSON, other API responses, and responses that set cookies get `private, no-store`.
- Scalev removes `Clear-Site-Data`, `Strict-Transport-Security`, `Alt-Svc`, `Report-To`, `Reporting-Endpoints`, `NEL`, `Service-Worker-Allowed`, and CDN cache headers from responses.
- Don't register a service worker. Scalev blocks it, so offline-capable PWAs don't work.
- Preview only: Preview asks for a password before any request reaches the app, including static files and API calls. A request without a Preview session gets Scalev's password page with HTTP 401, so a 401 password page from Preview doesn't mean the app is broken; check the deployment status instead of changing code. A session lasts one hour, after which `fetch` calls from an open page get the same 401. Webhooks and other server-to-server requests can't reach Preview; point them at Production. Every Preview response gets `private, no-store`. Don't use a `preview_password` query parameter; Scalev removes it before the app runs.
- Don't serve anything at `/.scalev/ready` or `/.scalev/preview-unlock`. Scalev uses these paths for deployment checks and the Preview password.
- Each request can use up to 50 ms of CPU time and 50 subrequests, such as `fetch` calls. Waiting on the network doesn't count as CPU time.
