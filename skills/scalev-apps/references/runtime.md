# Runtime

A static app needs only its built files. Server code runs on Cloudflare Workers, from the file that `worker` names in `scalev.json`. It has two shapes:

- **One `App` object** (the default): export a Durable Object class named `App`, and every request that isn't a file goes to the `App` object named `main`. Start here for small apps.
- **Your own Durable Objects** (CLI 0.8.0 or later): set `"handler": "worker"` and declare classes under `durableObjects`. Requests go to the worker's default export, which sends each one to the object it belongs to, such as one object per chat room, document or customer. Use this when one database would be shared by too many visitors, or when you need WebSockets per room.

Server code gets SQLite in every Durable Object, plus file storage, secrets and the bindings you declare, all described below. Other Cloudflare bindings such as D1, KV, Queues and Workers AI aren't available, and Scalev ignores bindings declared in `wrangler.toml` or `wrangler.jsonc`, so names like `this.env.DB` are undefined. Keep data in Durable Object SQLite and files in `FILES`.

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
- One instance of `App` handles every request, so all visitors share its database. One object handles about 1,000 requests per second; past that, move to your own Durable Objects.
- Dependencies must run in the Workers runtime. Node.js servers such as Express don't run; port their request handlers to `App.fetch` or host them elsewhere.

## Your own Durable Objects

```json
{
  "worker": "src/worker.js",
  "handler": "worker",
  "durableObjects": { "ROOMS": "ChatRoom" }
}
```

```js
import { DurableObject } from "cloudflare:workers";

export class ChatRoom extends DurableObject {
  async fetch(request) {
    return Response.json({ room: this.ctx.id.name });
  }
  async post(text) {
    this.ctx.storage.sql.exec("CREATE TABLE IF NOT EXISTS messages (body TEXT)");
    this.ctx.storage.sql.exec("INSERT INTO messages VALUES (?)", text);
  }
}

export default {
  async fetch(request, env) {
    const room = new URL(request.url).pathname.split("/")[2] || "lobby";
    if (request.method === "POST") {
      await env.ROOMS.getByName(room).post(await request.text());
      return new Response(null, { status: 204 });
    }
    return env.ROOMS.getByName(room).fetch(request);
  },
};
```

- `durableObjects` maps a binding name to a class the worker file exports. Binding names use capital letters, digits and underscores. `APP`, `VIBE_APP`, `ASSETS`, `AI`, `FILES` and names starting with `SCALEV_` are reserved, and a binding can't share its name with a secret.
- Each binding reaches any number of objects. `env.ROOMS.getByName(name)` returns the object for that name, creating it on first use. `idFromName`, `newUniqueId`, `idFromString` and `get` work too. Inside an object, `this.ctx.id.name` is its name.
- Every object has its own SQLite database, holding up to 10 GB. Objects run independently, so the app scales with the number of objects.
- Call an object's methods directly, as `post` above, or forward the request with `fetch`.
- `this.ctx.storage.setAlarm(time)` runs the object's `alarm()` method later. Use it for reminders, cleanup and retries.
- For WebSockets, answer the upgrade inside an object with `this.ctx.acceptWebSocket(socket)` and handle `webSocketMessage(socket, message)`. The object can sleep between messages without dropping connections.
- If the worker exports `App`, it stays available as `env.APP`.
- Removing a class from `durableObjects` keeps its data. Requests to its objects answer HTTP 410 until you add the class back, and then its data returns. Rolling back works the same way. Renaming or deleting a class and its data isn't available yet.
- `scalev init --template durable-objects` creates a chat app with this pattern.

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

`scalev dev` runs the build, `App`, your Durable Objects, SQLite, and file storage on your computer, and keeps their data in `.scalev/`. Hosted secrets aren't available locally, so code that needs a secret should report clearly when it's missing.

## Limits

- Each request can use up to 50 ms of CPU time and 50 subrequests, such as `fetch` calls. Calls to your own Durable Objects don't count as subrequests.
- Each app includes 100,000 requests per UTC month across hosted Preview and Production. A WebSocket counts once when it connects. Additional requests cost Volt. See [hosting and Volt](billing.md) for all five allowances and how to handle a suspension.
- A deployment uploads at most 20 MiB and 5,000 files.

## Recurring background work

Use [scheduled jobs](schedules.md) for recurring project tasks. The handler receives `(event, env)` outside the object's `fetch` method. Call `env.APP.getByName("main")` or your declared namespace. An individual object's `alarm()` remains independent and can still run object-specific reminders.
