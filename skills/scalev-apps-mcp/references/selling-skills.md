# Selling multiple skills

Use the [Sell MCP skills cookbook](https://dev.scalev.com/docs/sell-mcp-skills) for the end-to-end flow. Apply the patterns below only when needed. A seller with one public calculator can skip this guide.

## Bound each connection to what the buyer approved

Map a stable product ID to its skill IDs, tools, resource paths and required permissions. Authenticate the buyer and select the tenant on the server. During consent, show the client and requested products. Record the approved IDs, scopes, resource, buyer and client on that particular grant. Never use a wildcard meaning “everything in the current catalog” for consent to selected products.

At request time intersect the buyer’s **current** rights with that grant. Apply the same check when listing, opening a file, resuming a flow or calling a tool directly. For example, after validating the token and finding its active grant and the trusted product record, use a rule like this.

```js
function canUse(grant, buyer, product, permission) {
  return grant.buyerId === buyer.id &&
    grant.tenantId === buyer.tenantId &&
    product.tenantId === buyer.tenantId &&
    grant.approvedIds.includes(product.id) &&
    grant.scopes.includes(permission) &&
    buyer.activeProductIds.includes(product.id)
}
```

Derive the required permission from the operation. Refresh can preserve or narrow a grant, never add a product. A new purchase can entitle the buyer without authorizing a previously connected assistant. Ask for new consent to expand access. Losing a product must take effect even with an unexpired token. Keep unrelated grants independent.

## Decide how much to deliver

Keep a versioned catalog with stable IDs, a content version, a delivery mode and an explicit allowlist of files and tools. Keep private originals outside static output and public source. If using Scalev app file storage, read through the server, check the manifest and version before serving, and test that the right files exist in each environment. Never expose a generic file reader.

- **Topics** suit independent questions. Return the requested authorized section. Keep conversation history in the client when the server does not need it.
- **Guided steps** suit prerequisites. Return only the current step. Bind a random flow ID to the buyer, grant, product and version. Save minimal choices and enforce valid transitions and confirmation in server code. Make retries safe. Resume against the same version or ask the buyer to restart when it changes.
- **Calculations** belong in a typed tool. Test exact multiples, rounding, shortages, zero capacity and invalid inputs. Return the result the buyer needs. If the method must stay private, do not also expose it through a manifest, resource or fallback.

## Help buyers manage connections

In the seller’s own buyer portal, separate purchases from AI connections. Example section names are “Owned products” and “Connected apps”. Show the approved products for each client, the last successful use if recorded, and a way to reconnect or revoke just that grant. Revoke its access and refresh credentials together. Explain what to do for missing purchases, missing consent, expired sessions and unavailable content. Show an endpoint and connection instructions without printing secrets. Keep support diagnostics free of customer lists, conversation content and token values.

## Integrate a Scalev store when requested

A seller can keep an independent buyer system. For a seller using Scalev checkout or digital product access, choose the applicable source of truth.

- **Webhook setup.** For the seller’s own business, open **Settings → Developers → Webhooks → Add Endpoint**. Use the final public HTTPS URL on a host with public IPv4, select events and save as **Inactive** until the handler is ready. Private Preview requires an access check. When you save an **Active** endpoint, Scalev sends `business.test_event` with empty `data`. Verify the [signature](https://dev.scalev.com/docs/verifying-a-webhook-request) over the raw body with the business **Signing Secret** first. Acknowledge the test with HTTP 204 before checking `data.id`. Grant nothing. For other merchants, see [OAuth app webhooks](https://dev.scalev.com/docs/apps-webhooks).
- **One-time payment.** For [permanent access](https://dev.scalev.com/docs/sell-one-time-software-with-scalev), verify each delivery and deduplicate by top-level `unique_id`. Retain the purchased variants from `order.created`. Match `payment.received` by `data.id` and provision once per purchase, including when deliveries arrive out of order. A browser redirect proves no payment.
- **Recurring plan.** Follow [Sell subscription software with Scalev](https://dev.scalev.com/docs/sell-subscription-software-with-scalev). Verify [webhook signatures](https://dev.scalev.com/docs/verifying-a-webhook-request) over the raw body, deduplicate by top-level `unique_id`, and bind the verified purchase to the right account. A created order alone grants nothing. Map live items by `variant.unique_id`, observe the paid period and item revocation, and reconcile stale or out-of-order events. Scheduled cancellation can leave access active until the paid period ends.
- **Storefront sign-in.** Follow [Storefront auth](https://dev.scalev.com/docs/storefront-api-auth). In the store editor, choose **Storefront API → Open**. Copy the **Public Store ID**, generate a key under **Public API Keys** and add each origin under **Allowed Browser Origins**. Use the publishable key on public store routes. Verify the customer bearer token against `GET /v3/stores/{store_id}/customers/me` with the configured store’s `unique_id`. Match the returned store and take the customer ID from the verified profile. The AI client receives only the app’s own access token.
- **Digital variant ownership.** From the Worker, use a restricted credential with `product:read` for [list variant customers](https://dev.scalev.com/reference/listvariantcustomers). Map the saved variant’s `variant_...` ID, available via **Salin** next to **Unique ID** for a single variant or **Copy Unique ID** in the variant row menu. Match both `customer.id` and `store.id` against the verified numeric IDs. Search is partial and results are paginated. Follow cursors to an exact match or fail closed. Never use a result count, email substring, customer account status or the first row as proof. The list does not establish a subscription end date. Use the subscription record when time matters. Return only the access decision to the client.

Keep business credentials in the Worker. The [managed business API connection](https://dev.scalev.com/docs/use-the-scalev-api-in-apps) reaches live data from both hosted environments. Use simulated data until authorized to test the integration. Deny access when verification is inconclusive and distinguish a temporary service error from a missing purchase.

## Test a catalog upgrade

Keep the same issuer, database and client through this exercise. Use fixtures first.

| Change | Required result |
| --- | --- |
| Buyer owns A and B but authorizes only A | B stays hidden and a direct request for B fails |
| Buyer authorizes A and B, then the seller adds C and the buyer acquires it | Old grant still allows only A and B, including after refresh if supported |
| Buyer connects again and approves C | The new connection can use C. The previous one still cannot |
| Revoke only the previous connection | Its token fails and the new connection still works |
| Remove ownership of C | Even the newer connection loses C on the next check |
| Supply a matching name in another store or an incomplete lookup | No private data is returned |

Record whether each test used fixtures, live purchase verification or a real AI client. These are designs for a paid service, beyond the invite-only Stockroom demo.
