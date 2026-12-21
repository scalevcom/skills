# Protect the buyer’s MCP endpoint

For a deliberately public server, keep the dataset and operations safe for anonymous callers. For private use, start with an existing buyer identity and the target client’s connection options. Use a supported server-side authorization library or an existing provider that implements [MCP authorization](https://modelcontextprotocol.io/specification/latest/basic/authorization). The app can operate its own issuer on its published HTTPS host. **Settings → Developers → OAuth Apps** registers clients that request access to a Scalev business. Skip that step for your own buyer login and AI client consent. A website login cookie alone will not authenticate a desktop assistant.

## Keep the credentials separate

| Credential | Where it belongs |
| --- | --- |
| Seller’s Scalev CLI session | Local development and deployment |
| Temporary Preview access | Seller testing on that Preview host |
| Buyer’s login, for example an invite or an existing account | Seller’s sign-in page |
| OAuth access token for the app | AI client sends it to the app’s MCP endpoint |
| Business API key or upstream OAuth token, if needed | Worker calls the authorized upstream API |

Never send the client’s MCP token upstream or put login keys, bearer values or Preview access in prompts, URLs, source or logs. A per-buyer API key can work with clients that let users set headers. If using that approach, issue high-entropy revocable keys and describe the manual setup accurately.

## Make OAuth work in a real client

1. Put authorization ahead of **all** protected MCP requests, including discovery of tools, skills and resources. Leave OAuth discovery public. An anonymous request should receive HTTP 401 and a Bearer challenge pointing to resource metadata, typically `/.well-known/oauth-protected-resource/mcp`. Advertise the canonical HTTPS resource URL and issuer for this environment. Check issuer metadata and exact endpoint URLs from a clean client.
2. Select registration and callbacks for the actual client. Stockroom used public dynamic registration with a loopback callback for Codex. Restrict native redirects to the registered loopback host and path, allowing the ephemeral port to vary. For a hosted client verify its documented registration method and exact HTTPS callback. Never accept arbitrary redirect destinations or trust a self-reported client name.
3. Authenticate the buyer in the browser. Explain the client, what it can read or change, and where approval returns them. Support denial. Validate the request and protect the form against CSRF and framing. Use authorization code with PKCE S256, client state validation and short-lived single-use codes. Bind each code to its client, redirect URI, resource, buyer, approved scope and PKCE challenge. Consume it atomically. Avoid a check followed by an asynchronous gap before consumption.
4. Use short-lived, revocable credentials. Validate the issuer, resource audience, expiry, permissions and current buyer access on every request. Keep opaque token digests and grant state in server-side storage such as Durable Object SQLite. If you support refresh, rotate tokens and handle replay. Otherwise tell buyers when to reconnect. Restrict credentials and state to their own environment and apply rate limits to registration and login.
5. Enforce paid access in the Worker. Check a verified purchase or live subscription before returning protected data. Apply the policy to listings, direct reads, tool calls and compatibility tools. Never infer access from a successful login, a redirect after checkout or a buyer ID in model arguments. See the advanced section of the main skill for multiple products.

## Avoid two routing failures

- **The consent URL returns the homepage.** A build containing a static `index.html` can serve that page for unmatched GETs accepting `text/html`. In Stockroom the Worker served both `/` and the consent route. The asset directory contained only JS and CSS. Test a direct browser navigation with the same Accept header, including after a rebuild. Keep stale indexes out of the deployed directory.
- **The consent POST returns 403 only in Preview.** Inspect the browser’s Origin and the CSRF cookie. Preview can set `Referrer-Policy: no-referrer`, producing an opaque Origin on a form POST. Stockroom set `<meta name="referrer" content="same-origin">` on its own consent page, submitted to the same origin and retained strict Origin and CSRF checks. Use one hostname from start to finish. Never whitelist an opaque Origin to silence the error.

## Acceptance checks

- Test cancel, wrong login, wrong client, mismatched redirect and resource, invalid verifier, duplicate code exchange and a revoked token. Assert that no protected tool ran. Check that the browser cannot fetch source Markdown from an asset path.
- Use an invited test buyer with no seller session. Inspect the actual client’s login flow and tool trace. A native Skills SDK test and a model using compatibility tools prove different capabilities. Report them separately.
- For Codex CLI with a public desktop registration endpoint, run the following in an authorized test profile. Replace the hostname with the app’s published host. Remove temporary test connections after the run.

```sh
codex mcp add stockroom --url https://your-app.example/mcp
codex mcp login stockroom --oauth-client-registration dcr
```

The full Stockroom test used an invited buyer, a 30-minute read grant and fictional stock. It established that Codex could read the guides and use the tools. It did not exercise checkout, subscriptions, refresh tokens or other AI clients.
