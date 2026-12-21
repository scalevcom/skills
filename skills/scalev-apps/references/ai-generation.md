# AI generation

Use this flow when the app generates content for its users. Scalev manages provider credentials. Keep proprietary instructions, authorization and spending decisions in server code. The buyer receives the result through your app.

## Choose the model in code

Read [Generate text, images, video, and speech](https://dev.scalev.com/docs/generate-with-ai) for supported inputs. Use `env.AI` in a Worker or `this.env.AI` in the main `App` during a request. On a hosted app, call `const { models } = await env.AI.models()`. Match the entry's `kind` and `id`, check `fields` and pass its supported settings in `modelOptions`. Set `model` on each call. Keep buyer input separate from model choice, instructions and cost limits.

| Call | Inputs | Example model and option |
| --- | --- | --- |
| `AI.text` | `prompt` or `messages`, `maxTokens` | `deepseek` with `reasoning` |
| `AI.image` | `prompt`, `width`, `height`, up to four `references` | `flux-2-klein-4b` with `guidance` |
| `AI.video` | `prompt`, `duration`, `resolution`, one optional reference | `veo-3.1-fast` with `aspectRatio` and `audio` |
| `AI.audio` | Spoken `text`, `voice`, `language`, `format` | `eleven-flash-v2-5` with `speed` |

Use `references: [{ key: order.photoKey }]` for an authorized image in this environment's `FILES` or `references: [{ url: publicImageUrl }]` for a direct public HTTPS image. Check ownership before accepting a file key.

## Submit once per order item

Authenticate the buyer. Load the paid order, file key and approved whole-Volt budget from your database. Rate-limit submissions. Persist the request inputs and a stable key for the order item and version. Reuse them on retries. Return an existing job when you already have its ID.

```js
const options = {
  model: "veo-3.1-fast",
  prompt: "Gently move closer to the product. Keep its label intact.",
  references: [{ key: order.photoKey }],
  duration: 4, resolution: "720p",
  modelOptions: { audio: false, aspectRatio: "16:9" },
  idempotencyKey: `order:${order.itemId}:video:v1`
}
const quote = await env.AI.quote("video", options)
if (!Number.isSafeInteger(order.budgetVolt) || quote.maximumVolt > order.budgetVolt) {
  throw new Error("Review the generation budget")
}
const job = await env.AI.video({ ...options, quoteId: quote.quoteId })
if (job.sample) return Response.json({ sample: true })
await saveJobForOrder(order.itemId, job.id)
return Response.json({ status: job.status })
```

Implement `saveJobForOrder` as an idempotent write. For `invalid_quote`, get a fresh quote and check the budget again. For `idempotency_conflict`, recover the original inputs. For `limit_reached` or `insufficient_volt`, show the merchant the relevant limit or wallet balance.

## Deliver the output

- Local development, private editor builds and Preview with paid AI off return samples. Show a placeholder and keep fulfillment pending. The merchant enables paid AI and sets optional daily and monthly limits per environment in **AI**. Production returns `ai_disabled` until enabled.
- Use `await env.AI.jobs.get(order.jobId)` for status. A named Worker export `async function onAIEvent(event, env)` receives `generation.completed` or `generation.failed` with the final job in `event.data`. Handle retries and polling together with a single fulfillment record per job ID.
- Scalev reserves the quoted maximum and settles automatically. Successful jobs charge whole Volt individually. Failed jobs release the reservation. A status read or callback retry leaves the charge unchanged.
- For a completed job, save `job.output.text` within 24 hours or read `await env.FILES.get(job.output.key)` after verifying order ownership. Serve media with `job.output.contentType` and `Cache-Control: private, no-store`. Media persists until the app deletes it.

Test sample handling first. With the merchant's approval, use hosted Preview to check one real job, callback delivery, one debit, zero remaining reservation and a retry returning the same ID. See [Generate a product video](https://dev.scalev.com/docs/generate-a-product-video).
