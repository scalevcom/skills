# Work with the Scalev CLI

Use this workflow for local HTML Mode development. Run `scalev pages --help` first. Inspect an action with `scalev help pages push --json` for usage and API details without executing it. If the command is missing, use `npx @scalev/cli@latest pages --help` with Node.js 22 or newer. If the installed release lacks Pages, use [MCP or the API](mcp.md). Do not switch credentials, businesses or tools to bypass missing permissions.

In an interactive terminal, run `scalev pages setup` in a fresh folder. It uses your current session and business or asks you to sign in and choose a business when needed. Setup installs this skill and writes only local files.

- For an existing HTML Mode page, select the page by name and slug, then a saved version. The terminal marks **Latest** and **Published** separately. Setup writes `index.html`. Keep the display ID and check for newer drafts.
- Choose **Start a new HTML Mode page or checkout locally** for a fresh page. Enter a name and slug. Setup writes `index.html` and `page.json`. For checkout, add the store and item settings before the first save.
- If `index.html` already exists, or a new page would replace `page.json`, keep your files and use `scalev skill install scalev-pages` to install just the skill. Use a fresh path for any pull.

Run commands from the page directory. If the current session has Apps access only, use `scalev auth login` to request Apps and Pages together. For a known business, use `scalev auth login --business BUSINESS_ID` or a scoped `SCALEV_API_KEY` supplied by the environment. Add `--with-page-tracking` at login only to manage tracking records. Keep secrets out of files, arguments and HTML. Use `--json` for automation.

Check `scalev auth status --json` and `scalev auth scopes` privately before writing. Use `scalev auth businesses` to confirm the target. Switch a saved profile with `scalev auth switch ID` only when asked. Check the CLI with `scalev update --check` and get permission before updating.

## Edit an existing page

1. Run `scalev pages list --json` and `scalev pages get PAGE --json`. Confirm the business, numeric page ID, slug, store and published display. Follow `--next-cursor` if needed.
2. Run `scalev pages displays list PAGE --json` and `scalev pages displays get PAGE DISPLAY --json`. Inspect the requested version. An unpublished page can lack a current display, and the published display can differ from the latest draft. Stop on a Builder display.
3. Pull the authored HTML with `scalev pages pull PAGE --display DISPLAY --out index.html`. Use a fresh path. For a legacy split document, inspect all source fields and preserve them during an intentional migration. Never use the public response as editor input.
4. Edit the HTML. Use `scalev pages validate PAGE --html index.html --if-latest LATEST --json` and inspect errors and warnings. Use the latest saved display ID for `LATEST`, even if the published version is older. Recheck the latest version. Run `scalev pages push PAGE --html index.html --if-latest LATEST --json` only after reconciling any newer edits. The version check precedes the write and cannot lock the page.
5. Read the saved display by its returned ID. Recheck the published selection. After a timeout, inspect the history before retrying. Do not create duplicate drafts.

An HTML-only push inherits the **latest** saved settings, even when you pulled an older document. For intentional settings changes, add the same `--file display.json` to validate and push. Use a writable display object without a `page_display` wrapper. Preserve checkout routing, metadata, CSP and tracking. Omit `tracking_config` on content edits. For tracking changes, follow the revision rules in [MCP and API](mcp.md).

## Start a draft

For a sales page, run `scalev pages create --name "Launch" --slug launch --html index.html --json`. For checkout, use `scalev pages stores list`, then `scalev pages stores products STORE` or `scalev pages stores bundles STORE`. Confirm the store before saving the first draft. Use actual variant or bundle price option IDs.

Use `scalev pages create --file page.json --html index.html --json` with the name, slug, `is_published: false` and a nested `page_display` holding the checkout settings. List the saved displays and verify the new one.

## Check a custom WhatsApp number

When verification is required, use `scalev pages phone check PAGE --display DISPLAY`. Use `scalev help pages phone` to inspect the supported actions. The phone owner can use `scalev pages phone verify PAGE --display DISPLAY` to enter a received code in a hidden prompt. Never ask for a code or private link in chat. Sending a code can use quota or Volt. Recheck status before publishing.

## Publish only with approval

Recheck the exact approved page and display, then run `scalev pages publish PAGE --display DISPLAY --yes`. Verify with `scalev pages get PAGE` and `scalev pages public PAGE`. Check the buyer URL separately before claiming a live result. Page metadata updates can take effect immediately. Never test by placing an order, starting a checkout intent or sending a conversion event.
