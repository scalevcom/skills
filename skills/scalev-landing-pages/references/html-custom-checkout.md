### Custom HTML checkout

Preserve existing custom JavaScript. Keep rendered fields, product choices, payment options and shipping UI consistent with `form_display`. For a new custom implementation, read the [landing page runtime](https://dev.scalev.com/docs/html-mode-runtime) and [success paths](https://dev.scalev.com/docs/html-mode-checkout-success-paths) before writing buyer code. In Studio use `read_runtime` with topic `checkout` and the settings section for field types. Use `edit_workspace` or `write_workspace` for code and keep `general.has_form` enabled in Studio settings. Keep a custom implementation custom.

Set the selected store and options on the form. Align `is_name_required`, `is_phone_required`, `is_email_required`, `is_address_required` and `is_location_required` with visible inputs. Keep `is_email` consistent with the email field. Disable courier search (`is_courier_search`), address and location requirements for a non-shipping order.

Use `window.Scalev` for buyer actions. Read `Scalev.data.get()` and render the store's actual `paymentMethodOptions`. Submit the selected value. Use public item IDs from runtime data. Only customer-defined prices take `customerPrice`. Use `Scalev.checkout.validateDiscount` for discounts and `shippingOptions` for delivery. Pass the selected shipping option intact. Refresh displayed totals with `estimateSummary` after any price-affecting choice.

Validate visible fields, disable duplicate submissions and await `Scalev.checkout.createOrder` once. Present recoverable errors without losing input. Follow the successful order's `redirectUrl` when supplied. Preserve any configured manual success path. Never hardcode fees, payment eligibility or a success URL that bypasses the flow.
