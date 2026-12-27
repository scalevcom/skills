# Sensitive actions in OAuth apps

Use the public /v3 API with a signed-in member for any operation that requires a sensitive permission. Only the user changes verification in **Scalev Auth → Account Security → Sensitive activities**. Verification starts on. Each choice applies across all businesses, devices, dashboards and apps. Never add an app switch, save the decision or infer it from a previous export.

## Separate consent from verification

Business consent lets the app request a scope. The member’s current role and data limits still apply. A one-time approval authorizes one exact request. It cannot grant a missing scope or change a preference.

| Download kind | Required list permission and scope | Additional sensitive scope |
| --- | --- | --- |
| `orders` | `order:list` | `order:export` |
| `customers` | `customer:list` | `customer:export` |

1. Register **Sign-in only** or **Sign-in and background integration** with the needed scopes and an exact HTTPS callback at `/oauth/callback` on your [custom domain](scalev-api.md#connect-other-merchants-with-oauth). A background installation token gets `403 interactive_login_required` for these exports. Never switch credentials to skip verification.
2. Start at `https://auth.scalev.com/oauth/login` with `response_type=code`, `client_id`, `redirect_uri`, random `state` and `nonce`, and S256 PKCE. Put `openid` first in `scope`. For optional customer downloads, send `scope=openid customer:list` and `optional_scope=customer:export` to reuse existing consent without requiring a reconnect.
3. Check callback state and issuer. From the server exchange the code within one minute at `POST https://api.scalev.com/v3/delegated/token` with HTTP Basic client authentication, `grant_type=authorization_code`, `code`, `redirect_uri` and `code_verifier`. Verify the ID token signature with `GET /v3/delegated/jwks` and validate issuer, audience, subject, timestamps and nonce. Keep tokens server-side. Use the access token as a bearer token and persist rotated refresh tokens.
4. Check the token’s `scope` and the member’s effective permissions at `GET /v3/delegated/profile`. Hide the action without list access. If the export scope is missing, ask only when the user clicks download. Start sign-in for the same `b_uid` with fresh state, nonce and PKCE. Keep the original scopes, move the export scope from `optional_scope` to `scope` and confirm the same user, business and new access before replacing the session. On cancellation keep the session and stop.

## Check each request

On your server, build and retain the final request for this member and business. Send only its method, path and complete body to `POST /v3/delegated/approval`. For an order export use a fresh UUID for each intentional operation.

```json
{
  "method": "POST",
  "path": "/v3/downloads",
  "body": {
    "kind": "orders",
    "action_id": "59eab886-007f-4c88-8642-2aa773a463bc",
    "filters": {"type": "complete", "tz": "Asia/Jakarta"}
  }
}
```

- Only `required: false` allows sending the original inner body directly without an approval header.
- For `required: true` require a nonempty `request` and `secret` and complete the popup below. Send the original inner body with `X-Scalev-Approval: <grant>`.
- Stop on errors, malformed responses, cancellation or a change of session, member, business or payload. The API checks current access and the user’s setting again on submission. If approval is rejected, recheck the request before retrying.

## Open Scalev Auth

1. Open `https://auth.scalev.com/login/approve?dashboard_origin=<encoded opener origin>`. Use the registered origin without a path and keep the opener connected. Offer a user-initiated button if the popup is blocked.
2. On **every** message require `event.origin === "https://auth.scalev.com"` and `event.source === popup`. On `scalev.approval.ready` send the ticket exactly once.

```js
popup.postMessage(
  { type: "scalev.approval.start", request: ticket.request, secret: ticket.secret },
  "https://auth.scalev.com"
)
```

3. Only after sending, accept `scalev.approval.done` with a nonempty `event.data.grant`. Return the grant to your backend for the pending request. The ticket and grant are each single-use and valid for 90 seconds. An opened prompt allows five minutes.
4. Stop on `scalev.approval.cancel`, timeout or popup closure. Remove listeners and timers and close the popup on all exit paths. Leave credential collection to Auth. Keep tickets and grants out of URLs, logs and persistent browser storage.

## Retrieve the download

On `202` use the returned `id` to poll `GET /v3/downloads/{id}`. When `ready`, fetch `GET /v3/downloads/{id}/file` as the same app, member and business. Neither step needs another prompt. After a lost submission response, repeat the check with the **same** action ID and body. To retry a failed or expired export, check again with the same `kind`, a **new** `action_id` and `retry_of` set to the original download ID in place of `filters`.

Test both verification settings, cancellation, malformed tickets, messages from a different origin or window, and a preference change before submission. See [Approve sensitive actions in OAuth apps](https://dev.scalev.com/docs/approve-sensitive-actions) for the public contract.
