# Runtime

A static app needs only its built files. Server code runs on Cloudflare Workers, from the file that `worker` names in `scalev.json`. It has two shapes:

- **One `App` object** (the default): export a Durable Object class named `App` to handle all requests remaining after Scalev serves build files. The default object is named `main`. Start here for small apps.
- **Worker handler**. Set `"handler": "worker"` and provide a default export with `fetch(request, env)`. It can handle requests directly, for example for a stateless MCP server, or route them to [your own Durable Objects](#your-own-durable-objects) declared under `durableObjects`.

Server code gets SQLite in every Durable Object, plus file storage, secrets and the bindings you declare, all described below. Scalev supplies the server-side `AI` binding for [asynchronous generation](ai-generation.md). Configure the app in `scalev.json`. Use only the bindings listed here. D1, KV, Queues and direct Workers AI bindings in Wrangler configuration apply only to your own Cloudflare deployments. Keep data in Durable Object SQLite and files in `FILES`.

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
- Dependencies must run in the Workers runtime. For Node.js servers such as Express, port the request handlers to `App.fetch` or host the server elsewhere.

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

- `durableObjects` maps a binding name to a class the worker file exports. Declare up to 32 distinct classes. Start each binding name with a capital letter and use up to 64 capital letters, digits and underscores. `APP`, `VIBE_APP`, `ASSETS`, `AI`, `FILES`, `EMAIL` and names starting with `SCALEV_` are reserved. Give each binding and secret a distinct name.
- Each binding reaches any number of objects. `env.ROOMS.getByName(name)` returns the object for that name, creating it on first use. `idFromName`, `newUniqueId`, `idFromString` and `get` work too. Inside an object, `this.ctx.id.name` is its name.
- Every object has its own SQLite database, holding up to 10 GB. Objects run independently, so the app scales with the number of objects.
- Call an object's methods directly, as `post` above, or forward the request with `fetch`.
- `this.ctx.storage.setAlarm(time)` runs the object's `alarm()` method later. Use it for reminders, cleanup and retries.
- For WebSockets, answer the upgrade inside an object with `this.ctx.acceptWebSocket(socket)` and handle `webSocketMessage(socket, message)`. Connections stay open while the object sleeps between messages.
- If the worker exports `App`, it stays available as `env.APP`.
- Removing a class from `durableObjects` keeps its data. Requests to its objects answer HTTP 410 until you add the class back, and then its data returns. Rolling back works the same way. Scalev retains each class and its data under the original class name.
- `scalev apps init --template durable-objects` creates a chat app with this pattern.

## SQLite

Use `this.ctx.storage.sql` inside a Durable Object. SQLite comes with the object. In Apps AI, ask for SQLite in the default `App` object. In a terminal, choose **Server with SQLite** during `scalev apps setup` in an empty folder, or run `scalev apps init --template sqlite` for a local starter. Preview and Production each have their own database. Deploying, publishing, and rolling back change the code and keep the data, so write schema changes that work on existing rows, such as `CREATE TABLE IF NOT EXISTS` and `ALTER TABLE ... ADD COLUMN`.

## File storage

Use `env.FILES` in a Worker or `this.env.FILES` in `App` to access the private file bucket. Its methods include `put(key, body)`, `get(key)`, `head(key)`, and `delete(key)`. Store each file's key in SQLite. Visitors see a file only when your app serves it from one of its routes.

- Preview and Production have separate storage, and files stay when you deploy, publish, or roll back.
- Files the user adds through Apps AI or `scalev apps files upload` go to Preview storage. Before publishing code that uses the file, copy it with `scalev apps files copy-to-production KEY`. In the Apps AI editor, use the folder icon to open **Preview files** and choose **Copy to Production**. Copying needs Apps Deploy permission.
- Ship images and other files the app always needs as static files in the build instead.
- To let browsers keep a file that every visitor may see, such as a blog image, return it with its real `Content-Type`, `Cache-Control: public, max-age=86400` and an `ETag`, and answer `If-None-Match` with 304. Keep private files and personalized responses under `Cache-Control: private, no-store`. Production keeps such a file in the visitor's browser for at most a day, and may serve it directly from Scalev's shared cache for up to an hour. A deleted file can keep loading until then, so give a replaced file a new key, for example one that includes a version or hash. See the caching rules in `hosting.md`, including how to check that a file is cached.

## Secrets

Read `env.NAME` in a Worker or `this.env.NAME` in `App`. On the app’s **App** tab, open **Secrets → Tambah secret**. Choose **Gunakan nilai berbeda** for distinct Preview and Production values. Creating a secret in the dashboard requires read access to secret names and write access to both environments. To rotate one value, choose **Ganti nilai** and the target environment. **Hapus secret** removes both values.

For [CLI entry](cli.md#secrets), use hidden prompts or a private pipe. Keep secret values out of files and chat. Manage the Scalev API connection separately under [Hubungkan Scalev API](scalev-api.md#connect-your-own-business).

## Local development

`scalev apps dev` runs the build, `App`, your Durable Objects, SQLite, and file storage on your computer, and keeps their data in `.scalev/`. Only hosted environments receive app secrets. Report a missing secret by name when running locally.

## Limits

- Each hosted HTTP request can use up to 1 second of CPU time and 250 subrequests, such as `fetch` calls. CPU time measures active processing. Calls to your own Durable Objects are exempt from the subrequest limit.
- Each automatic or manual job run can use up to 2 seconds of CPU time and 1,000 subrequests. The 60-second deadline includes network waits.
- Each app includes 100,000 requests per UTC month across hosted Preview and Production. A WebSocket counts once when it connects. Additional requests cost Volt. See [hosting and Volt](billing.md) for all five allowances and how to handle a suspension.
- A deployment uploads at most 20 MiB and 5,000 files.

## Recurring background work

Use [scheduled jobs](schedules.md) for recurring app tasks. The handler receives `(event, env)` outside the object's `fetch` method. Call `env.APP.getByName("main")` or your declared namespace. An individual object's `alarm()` remains independent and can still run object-specific reminders.

## Generate content with Volt

Use `env.AI` in a Worker or `this.env.AI` in the main App during a request. Read [AI generation](ai-generation.md) for model selection, quotes, sample jobs, callbacks and delivery through `FILES`.
