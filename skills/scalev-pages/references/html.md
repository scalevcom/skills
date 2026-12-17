## HTML Mode

Keep `render_mode` set to `html_mode`. A nonblank `html_document` is the entire authored source. Edit that document alone and preserve unrelated source, head content, script attributes, stylesheet links, language and SEO. If the source is split, read all relevant sections. An API replacement must include the complete HTML, CSS, JavaScript and any additional head code. Omitted legacy sections can be lost. Never stringify a page or display object inside a JSON request.

For a copy-only edit, change the requested text in place. A visible headline, browser `<title>` and dashboard page name are separate. Keep the other two intact. Do not reformat, restyle or modernize unrelated markup.

For a new page, use a full HTML document with a viewport, accessible controls and responsive layout. Put the offer and primary action in the initial HTML. Use real hosted assets, explicit image dimensions and fallback fonts. Avoid render-blocking font imports. Preserve the separate `csp_policy` and request only necessary permissions. Leave injected analytics and the reserved IDs `scalev-data` and `scalev-runtime` to Scalev.

Check narrow and wide screens for overflow, readable type, visible focus, keyboard access, broken images, blocked scripts and working CTA destinations. Keep the existing page usable while optional resources load. For a local mock, distinguish simulated data from the saved page and live traffic.
