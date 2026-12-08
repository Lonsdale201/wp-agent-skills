---
name: br-store-api-cart
description: Extend the native WooCommerce Store API shopper cart with Better Route StoreApiCartExtension. Use for namespaced cart response fields, read-only extensions, and cart/extensions updates using Cart-Token or a Store API nonce.
metadata:
  wp-skills-author: "Soczó Kristóf"
  wp-skills-contact: "mailto:lonsdale201@hotmail.com"
  wp-skills-plugin: "better-route"
  wp-skills-plugin-version-tested: "2.1.0"
  wp-skills-php-min: "8.3"
  wp-skills-last-updated: "2026-12-09"
---

# Extend a WooCommerce shopper cart

Use Better Route 2.1+ and PHP 8.3+. Register during `rest_api_init` before the
endpoints are served. Pick a namespace unique to the extension. WooCommerce
stores one update callback per namespace.

```php
use BetterRoute\Integration\Woo\StoreApiCartExtension;

add_action('rest_api_init', static function (): void {
    StoreApiCartExtension::register(
        namespace: 'acme-gifts',
        data: static fn (): array => ['gift' => (bool) WC()->session->get('acme_gift', false)],
        schema: static fn (): array => ['gift' => ['type' => 'boolean', 'readonly' => true]],
        update: static function (array $data): void {
            if (isset($data['gift']) && is_bool($data['gift'])) {
                WC()->session->set('acme_gift', $data['gift']);
            }
        }
    );
}, 5);
```

- Omit `update` for response-only data. Read the value at `extensions.acme-gifts.gift` in `GET /wc/store/v1/cart`.
- To update, send `{"namespace":"acme-gifts","data":{"gift":true}}` to `POST /wc/store/v1/cart/extensions` with the shopper's Cart-Token or Store API nonce. A missing `data` becomes an empty array. Validate inputs in the callback. WooCommerce recalculates totals and returns the cart.
- Registration returns `true` on success, `false` if the required Store API is unavailable, or a `WP_Error`. With the API available, blank namespaces and the literal `'0'` yield `invalid_cart_extension_namespace`. Use a strict success check if the integration is required.
- Expose only shopper-visible data. In a smoke test, update cart A, then read cart B with a separate session to verify isolation. Merchant order writes and their permissions are covered by `br-woo-routes`.

## References

- [Public API and example](https://github.com/Lonsdale201/better-route/blob/v2.1.0/README.md#extend-the-native-store-api-cart)
- [Registrar implementation](https://github.com/Lonsdale201/better-route/blob/v2.1.0/src/Integration/Woo/StoreApiCartExtension.php)
- [HTTP integration test](https://github.com/Lonsdale201/better-route/blob/v2.1.0/tests/smoke/store-api-http.py)
