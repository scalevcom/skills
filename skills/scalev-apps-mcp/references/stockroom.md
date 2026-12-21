# A small public Stockroom server

Use this example in a new local folder with Node.js 22+ and the Scalev CLI. It serves **public, fictional data**. It has no login. Complete the buyer access design in the main skill before using private content. The numbers below make it easy to check that the assistant used the tool.

```sh
npm init -y
npm install @modelcontextprotocol/server@2.5.0 zod@4
npm install --save-dev @modelcontextprotocol/client@2.5.0
mkdir -p skills/restock-planning/references
```

Create `scalev.json`. In an existing project, merge the relevant fields and preserve its links, build and other routes.

```json
{
  "version": 1,
  "handler": "worker",
  "worker": "worker.js",
  "build": "node build.mjs",
  "compatibilityDate": "2026-05-18"
}
```

## Describe the workflow

Create `skills/restock-planning/SKILL.md`.

```markdown
---
name: restock-planning
description: Calculate how many cases of coffee to buy for a given number of days.
---

Read the purchasing rules in `references/purchasing.md`. Ask for the planning horizon
if it is missing. Call `calculate_restock` with the requested days. Report the
number of cases and bags and explain the rounding. No order is placed.
```

Create `skills/restock-planning/references/purchasing.md`.

```markdown
The shop has 12 bags and sells 3 a day. Add two safety days to the requested
horizon, subtract stock on hand and round any shortage up to cases of six.
```

## Package only the intended material

Create `build.mjs`. The Node loader runs before the Worker is bundled. This example permits exactly two files. Keep `.scalev/` out of Git and the public asset directory.

```js
import { mkdir, readFile, writeFile } from 'node:fs/promises'
import { loadSkills } from '@modelcontextprotocol/server/ext/skills/node'

const { entries } = await loadSkills('./skills', { strict: true })
const root = 'skill://restock-planning/'
const paths = ['SKILL.md', 'references/purchasing.md']
if (entries.length !== 1 || entries[0].uri !== root + paths[0]) throw Error('Unexpected skill')
const files = {}
for (const { uri } of entries[0].resources) {
  const path = paths.find(p => root + p === uri)
  if (!path) throw Error('Unexpected resource')
  files[uri] = await readFile('skills/restock-planning/' + path, 'utf8')
}
if (paths.some(p => !Object.hasOwn(files, root + p))) throw Error('Missing resource')
await mkdir('.scalev', { recursive: true })
await writeFile('.scalev/catalog.json', JSON.stringify({ entries, files }))
```

## Serve both client types

Create `worker.js`. The [MCP Skills extension](https://skills.extensions.modelcontextprotocol.io/specification/beta/skills) lets a compatible client discover a manifest and read its files. The three discovery tools below are an application convention for other clients. Both paths share the same source. For a tools-only service you can omit the entire skill catalog, attachment, discovery tools and build step.

```js
import { createMcpHandler, McpServer } from '@modelcontextprotocol/server'
import { SkillsExtension } from '@modelcontextprotocol/server/ext/skills'
import { z } from 'zod/v4'
import { entries, files } from './.scalev/catalog.json'

const [entry] = entries
const name = z.literal('restock-planning')
const reference = 'references/purchasing.md'
const skills = new SkillsExtension({
  source: {
    list: async () => ({ skills: entries }),
    get: async uri => uri === entry.uri ? entry : undefined,
    read: async uri => Object.hasOwn(files, uri)
      ? { text: files[uri], mimeType: 'text/markdown' } : undefined,
    listResources: async () => [{ uri: entry.uri, name: entry.frontmatter.name, mimeType: 'text/markdown' }]
  }
})

function createServer() {
  const server = new McpServer({ name: 'coffee-demo', version: '1.0.0' })
  skills.attach(server)
  function tool(id, description, schema, run) {
    server.registerTool(id, {
      description, inputSchema: z.strictObject(schema),
      annotations: { readOnlyHint: true, openWorldHint: false }
    }, async input => {
      const result = run(input)
      return { structuredContent: result, content: [{ type: 'text', text: JSON.stringify(result) }] }
    })
  }
  tool('list_skills', 'Find available workflows', {}, () => ({ skills: [entry.frontmatter] }))
  tool('get_skill', 'Load a workflow and list its files', { name }, () => ({
    instructions: files[entry.uri], resources: [reference]
  }))
  tool('get_skill_resource', 'Read a listed workflow file', { name, path: z.literal(reference) },
    () => ({ text: files['skill://restock-planning/' + reference] }))
  tool('calculate_restock', 'Recommend cases for the sample coffee lot',
    { days: z.number().int().min(1).max(90) }, ({ days }) => {
      const cases = Math.ceil(Math.max(0, (days + 2) * 3 - 12) / 6)
      return { cases, bags: cases * 6 }
    })
  return server
}

const mcp = createMcpHandler(createServer, { maxRequestBodySize: 65536 })
export default {
  fetch(request) {
    const url = new URL(request.url)
    if (url.pathname !== '/mcp') return new Response('Not found', { status: 404 })
    const origin = request.headers.get('Origin')
    if (origin !== null && origin !== url.origin) return new Response('Forbidden', { status: 403 })
    return mcp.fetch(request)
  }
}
```

## Check the result

Start `scalev apps dev`. Save this as `check.mjs` and run `node check.mjs` in a second terminal. The CLI prints the server origin. Append `/mcp` and pass the full URL to `node check.mjs` if the host or port differs.

```js
import assert from 'node:assert/strict'
import { Client, StreamableHTTPClientTransport } from '@modelcontextprotocol/client'
import { SkillsClient } from '@modelcontextprotocol/client/ext/skills'

const url = new URL(process.argv[2] || 'http://127.0.0.1:8792/mcp')
const client = new Client({ name: 'coffee-check', version: '1.0.0' },
  { versionNegotiation: { mode: 'auto' } })
const call = (name, args = {}) => client.callTool({ name, arguments: args })
try {
  await client.connect(new StreamableHTTPClientTransport(url))
  const catalog = new SkillsClient(client)
  const { skills } = await catalog.list()
  const { skill } = await catalog.get(skills[0].uri)
  const name = (await call('list_skills')).structuredContent.skills[0].name
  const guide = (await call('get_skill', { name })).structuredContent
  const path = guide.resources[0]
  const file = await catalog.read(skill, path)
  assert.equal(file.verified, true)
  assert.equal(file.text, (await call('get_skill_resource', { name, path })).structuredContent.text)
  assert.deepEqual((await call('calculate_restock', { days: 14 })).structuredContent, { cases: 6, bags: 36 })
  assert.equal((await call('calculate_restock', { days: 0 })).isError, true)
  await assert.rejects(client.readResource({ uri: 'skill://restock-planning/private.md' }))
  console.log('Both interfaces passed. Expected 6 cases or 36 bags.')
} finally {
  await client.close()
}
```

Connect the intended desktop assistant to this URL and ask it to follow the restock workflow for 14 days. Inspect how it discovered the skill, retrieved the policy and called the calculator. For this one lot the target is 48 bags. Subtract the 12 on hand to get 36 bags, exactly six cases. Repeat with 13 days to exercise rounding.

## Check hosted Preview

When the user requests a hosted test, run `scalev apps setup` from this folder if it is still unlinked. Select the app by name or create one. Setup keeps `scalev.json` and skips the starter menu. Confirm the business with `scalev auth` and the app with `scalev apps get`. Deploy with `scalev apps deploy --json` and keep the returned `deployment_id` and `preview_url`.

Use the CLI to send a request through the private Preview gate.

```sh
scalev apps preview fetch /mcp --method POST --fail \
  --header 'Content-Type: application/json' \
  --header 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"check","version":"1"}}}'
```

Expect `coffee-demo` in the initialization result. A browser visit sends a GET and cannot verify the tool. Keep Preview tokens private. After an explicitly requested publish, run `node check.mjs https://YOUR_HOST/mcp` against the public example. For a protected service, use an [authorized buyer client](buyer-access.md#acceptance-checks).
