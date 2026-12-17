## Checkout flow

Preserve the current step, selected products, buyer fields, shipping, tracking and post-payment behavior outside the requested change. If this step has no form, preserve that role. An introduction, upsell, downsell or thank-you step does not need new buyer inputs. Keep existing routing and eligibility decisions under Scalev's control. Do not treat an order ID or return URL as proof of payment.

For an order form, use a verified store and its sellable options. The settings arrays `variant_ids` and `bundle_price_option_ids` contain numeric variant and bundle price option IDs. A product ID or bundle ID identifies the parent. The browser uses separate public identities. If the selected variant is no longer available, stop before saving. Explain the issue and ask which replacement the merchant approves, even if only one option remains. Never change an offer, store, destination or required buyer field just to pass validation.

Show required buyer inputs and match shipping, location and address settings to the offer. Never hide required fields or fill them with invented buyer data. Preserve the configured success page, PayLink or post-payment destination. Simulate checkout only in a preview or isolated test. Check validation errors, one successful simulated order per submission, the resulting destination and recovery from failure. Never test with a real purchase.
