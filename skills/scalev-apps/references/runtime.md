# Runtime

A static app needs only its built files. Server code runs on Cloudflare Workers, in a Durable Object class named `App` exported from the file that `worker` names in `scalev.json`.

`App` gets SQLite, file storage and secrets, described below. Other Cloudflare bindings such as D1, KV, Queues and Workers AI aren't available, and Scalev ignores bindings declared in `wrangler.toml` or `wrangler.jsonc`, so names like `this.env.DB` are undefined. Keep data in SQLite and files in `FILES`.

## The App class

```js
import { DurableObject } from "cloudflare:workers";

export class App extends DurableObject {
  constructor(ctx, env) {
    super(ctx, env);
    ctx.storage.sql.exec(
      "CREATE TABLE IF NOT EXISTS notes (id INTEGER PRIMARY KEY, body TEXT NOT NULL)"
    );
  }

  async fetch(request) {
    const url = new URL(request.url);
    if (url.pathname === "/api/notes" && request.method === "GET") {
      const notes = this.ctx.storage.sql
        .exec("SELECT id, body FROM notes ORDER BY id DESC")
        .toArray();
      return Response.json(notes);
    }
    return new Response("Not found", { status: 404 });
  }
}
```

- A request for a file in the build output gets that file. Every other request goes to `App.fetch`.
- One instance of `App` handles every request, so all visitors share its database.
- Dependencies must run in the Workers runtime. Node.js servers such as Express don't run; port their request handlers to `App.fetch` or host them elsewhere.

## SQLite

Use `this.ctx.storage.sql`. Preview and Production each have their own database. Deploying, publishing, and rolling back change the code and keep the data, so write schema changes that work on existing rows, such as `CREATE TABLE IF NOT EXISTS` and `ALTER TABLE ... ADD COLUMN`.

## File storage

Use `this.env.FILES`, a private Cloudflare R2 bucket: `put(key, body)`, `get(key)`, `head(key)`, and `delete(key)`. Store each file's key in SQLite. Visitors see a file only when your app serves it from one of its routes.

- Preview and Production have separate storage, and files stay when you deploy, publish, or roll back.
- Files the user adds through Apps AI or `scalev files upload` go to Preview storage. Copy one to Production with `scalev files copy-to-production KEY`.
- Ship images and other files the app always needs as static files in the build instead.
- To let browsers keep a file that every visitor may see, such as a blog image, return it with its real `Content-Type`, `Cache-Control: public, max-age=86400` and an `ETag`, and answer `If-None-Match` with 304. Never send these headers for private files, or for responses that depend on who is signed in. Production keeps such a file in the visitor's browser for at most a day, and may also serve it from Scalev's shared cache for up to an hour without running your route. A deleted file can keep loading until then, so give a replaced file a new key, for example one that includes a version or hash, instead of overwriting it. See the caching rules in `hosting.md`, including how to check that a file is cached.

## Secrets

Read API keys and tokens from `this.env.NAME`. Each secret has a Preview value and a Production value, which the user sets under **Settings → Secrets** on the project page or with `scalev secrets set NAME`. Never write a value into code or files, and never ask the user to paste one into chat.

## Local development

`scalev dev` runs the build, `App`, SQLite, and file storage on your computer, and keeps their data in `.scalev/`. Hosted secrets aren't available locally, so code that needs a secret should report clearly when it's missing.

## Limits

- Each request can use up to 50 ms of CPU time and 50 subrequests, such as `fetch` calls.
- A business gets 100,000 hosting requests per calendar month (UTC), across Preview and Production of all its apps. After that, its apps answer HTTP 429 until the next month.
- A deployment uploads at most 20 MiB and 5,000 files.
