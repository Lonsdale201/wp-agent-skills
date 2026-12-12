---
name: lw-pixel-server-conversions
description: >-
  Trace LW Pixel server conversions and WooCommerce purchases through Meta CAPI, GA4 Measurement Protocol, Pinterest and ChatGPT Ads. Use for missing checkout context, lw_pixel_capi_send_purchase, event IDs, Action Scheduler, retry decisions and duplicate order events.
metadata:
  wp-skills-author: "Soczó Kristóf"
  wp-skills-contact: "mailto:lonsdale201@hotmail.com"
  wp-skills-plugin: "lw-pixel"
  wp-skills-plugin-version-tested: "1.5.7"
  wp-skills-wp-version-tested: "7.2"
  wp-skills-php-min: "8.0"
  wp-skills-last-updated: "2026-12-12"
---

# LW Pixel server conversions

Use `wp lw-pixel status` to identify active integrations. Check each server toggle and credential independently of the [browser pixel](../lw-pixel-consent-events/SKILL.md). The Meta provider checks `fb_capi_enabled`, pixel ID and token. Never print tokens or raw checkout context.

## Trace a purchase in order

1. **Capture.** Classic checkout uses `woocommerce_checkout_order_processed`. Blocks use `woocommerce_store_api_checkout_order_processed`. Check the presence of `_lw_pixel_capi_context` via the WooCommerce order object. The context records consent per active provider. Sending needs a granted decision and user agent. A manually created order may lack both. Review `lw_pixel_capi_purchase_consent` for Meta and `lw_pixel_server_purchase_consent` (decision, order, provider) for all providers. Never reconstruct visitor consent from the current admin session.
2. **Trigger.** Meta normally uses the thank-you hook. With `fb_order_enrich` it uses processing/completed instead. The other server providers use processing/completed. The shared purchase check excludes failed and cancelled orders. A thank-you event alone cannot establish settlement.
3. **Dispatch.** Look for `lw_pixel_capi_send_purchase` in Action Scheduler, group `lw-pixel`. Enqueue failure can fall back to shutdown. Confirm the trigger and the provider settings at execution. The worker takes an order lock, checks provider-specific markers and builds events from checkout context.
4. **Deduplicate.** Compare the browser and server event IDs. `EventId::for_order()` uses `order-`, eight hex characters derived from the home URL, a hyphen and the order ID. Check the browser marker `_lw_pixel_purchase_tracked` independently of Meta's `_lw_pixel_capi_purchase_tracked` or `_lw_pixel_server_purchase_{provider}` for others.
5. **Observe.** Log only provider, success and HTTP status from `lw_pixel_server_response`. Verify receipt in the provider's test console. A missing context after a successful send can be normal cleanup. Avoid clearing markers or replaying paid orders to diagnose a missing dashboard entry.

## Interpret repeated calls

Two explicit calls to the purchase sender for each synthetic WooCommerce 11.3.2 order produced these results with intercepted Meta HTTP responses.

| Checkout decision and result | Attempts | Meta marker |
|---|---:|---|
| Denied | 0 | absent |
| Granted, positive value, HTTP 200 | 1 | `1` |
| Granted, zero value, HTTP 400 | 1 | `skipped` |
| Granted, positive value, HTTP 500 | 2 | absent |

A rejected nonpositive value can be marked skipped on a 4xx response except 401, 403, 408 and 429. An absent marker can leave a later call eligible. The two calls above do not establish an automatic retry schedule.

## Extend delivery

The `lw_pixel_server_providers` filter receives a list of `ServerProviderInterface` objects. Preserve existing entries and choose a unique ID. The registry indexes instances by ID, so a collision replaces an earlier provider. Check category mapping and consent for a new ID before enabling it.

Use the provider filter that owns the payload. Each receives the event array and event name. Preserve the event ID and avoid logging the body.

| Provider | Filter |
|---|---|
| Meta | `lw_pixel_capi_event_body` |
| GA4 | `lw_pixel_ga4_mp_event` |
| Pinterest | `lw_pixel_pinterest_capi_event` |
| ChatGPT Ads | `lw_pixel_chatgpt_capi_event` |

## Other events

For non-purchase events inspect `EventDispatcher` and `DispatchQueue`. Server page events default to private requests (logged in or `DONOTCACHEPAGE`). Review `lw_pixel_server_page_event` before changing that decision. Cached HTML can be served without invoking WordPress. Follow the separate `lw_pixel_server_send` path or post-response delivery. Pinterest's checkout event means completed purchase, so test an initiated checkout separately.

## Sources

[CheckoutContext, OrderEnrich, ServerPurchase and providers](https://github.com/lwplugins/lw-pixel/tree/v1.5.7/includes/Server) and [provider coverage](https://github.com/lwplugins/lw-pixel/blob/v1.5.7/README.md).
