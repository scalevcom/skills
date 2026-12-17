# Work through Scalev MCP

Use the business tools from the connected Scalev server. With API access instead, use the corresponding operations in the [Landing Pages API](https://dev.scalev.com/docs/landing-pages-api). Never put a business credential in page code. Studio workspace tools are specific to its editor.

## Select the target

1. Call `get_me`. Select the intended connected business. When several are available and the target is unclear, ask. Pass its `unique_id` as top-level `business_unique_id` on business calls.
2. Use `search` for operation schemas, scopes and the indicated execution tool. Read `get_docs` topic `landing_pages_api` before writing. For checkout code, read `html_mode_runtime` and `html_mode_checkout_success_paths`. A missing scope is a reason to stop that action.
3. For an existing page, use `list_landing_pages`, then `get_landing_page`. Check the page ID, slug, render mode, locked store and current published display ID. Stop on Builder. A public rendering payload is unsuitable as an editing source.
4. Use `list_landing_page_displays` and `get_landing_page_display` to read the requested saved version. Follow cursors. The published version can differ from the latest draft. For “continue my draft” use that draft. For “copy the live page” use the published display. Clarify genuinely ambiguous versions. Unsaved Studio edits are only available in Studio.

## Prepare and check

For checkout, look up the intended store and its sellable items via `search` and `get` on the business stores, store products and store bundles operations. Use the numeric store ID and selectable IDs from `variants[].id` or `bundle_price_options[].id`. A first checkout save binds the store even on a draft. Resolve uncertainty before saving. Keep the same `form_display.store_id` on later versions. Do not attach a form to a plain sales page.

For a content edit, work from the complete source. Preserve the existing checkout, flow routing, CSP, metadata and tracking. Send documented writable fields only. Do not send Builder fields such as `general`, `main` or `sidebar`. Omitting `tracking_config` preserves configured tracking. An empty configuration clears selections. For an intentional tracking change, retain all bindings and event metadata, use `tracking_config_write_version: 1` and supply the latest editor `tracking_config_revision` for an existing owner. On conflict, reload and reconcile before resubmitting.

## Save and verify

- **New page.** Use `create_landing_page` with a name, slug, `is_published: false` and nested `page_display` containing `render_mode: "html_mode"`, the complete `html_document` and applicable settings. There is no page ID for separate display validation yet. A nested draft may be absent from the current published display. List and read back the saved version.
- **Existing page.** Recheck for intervening edits. Use `validate_landing_page_display` with `page_id` and the proposed display as `body`. Inspect `valid`, warnings and field errors even on HTTP success. Repair the reported issue before retrying. Save the validated body with `create_landing_page_display`. Use the returned display ID to read back the saved document and confirm the published selection stayed unchanged. Page metadata changes use `update_landing_page` and may affect a live page immediately.
- **Uncertain outcome.** After a timeout, check page and version history before repeating a write. Never blindly recreate a page or draft. If the live selection or intended draft changed, reconcile before continuing.
- **Publish only when requested.** Recheck the page and the exact approved version. Call `update_landing_page` with `is_published: true` and that `current_page_display_id`. Confirm the selection with `get_landing_page`. Inspect `get_landing_page_public_view` for rendering data. Check the public URL separately before claiming a live browser verification. Never submit a real order as a test.

For custom WhatsApp verification, discover `checkLandingPagePhone` for status. Keep sending, code entry and reverse verification in the owner’s terminal or dashboard. Do not request codes or private links in chat.
