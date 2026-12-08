---
name: br-cors-public-client
description: Configure Better Route CORS policies for browser clients. Use for handler-specific origins, credentialed requests, OPTIONS preflight, overlapping routes, and WordPress 7.2 rest_allowed_cors_methods filters.
metadata:
  wp-skills-author: "Soczó Kristóf"
  wp-skills-contact: "mailto:lonsdale201@hotmail.com"
  wp-skills-plugin: "better-route"
  wp-skills-plugin-version-tested: "2.1.0"
  wp-skills-php-min: "8.3"
  wp-skills-last-updated: "2026-12-09"
---

# better-route: CORS and preflight

Define an explicit origin policy and attach it before declaring the routes that should inherit it.

```php
use BetterRoute\Middleware\Cors\CorsMiddleware;
use BetterRoute\Middleware\Cors\CorsPolicy;

$cors = new CorsMiddleware(new CorsPolicy(
    allowedOrigins: ['https://app.example.com'],
    allowedMethods: ['GET', 'POST', 'PATCH', 'DELETE', 'OPTIONS'],
    allowCredentials: true,
    maxAgeSeconds: 600,
));

$router->middleware([$cors]);

$router->get('/catalog', $catalog)->publicRoute();
$router->patch('/account', $update)
    ->protectedByMiddleware('cookieNonce')
    ->middleware([$cookieNonce]);

$router->options('/account', static fn () => null)
    ->publicRoute();
```

Router middleware is captured when each route is declared. Add global/group CORS before declaring those routes, or attach it per route.

## Matching and method filtering in 2.1

The WordPress dispatcher binds the policy to the selected handler. GET and POST
on one path may carry different policies. Preflight selects by the requested
method and follows WordPress route order, including for overlapping patterns.
An accepted preflight returns 204. A rejected origin returns 403 when rejection
is enabled. Explicit OPTIONS handlers still need an explicit permission intent.

On WordPress 7.2 the final `Access-Control-Allow-Methods` is the intersection
of the endpoint policy and the methods WordPress sends after
`rest_allowed_cors_methods`. If the intersection is empty the header is omitted.
Earlier cores use the endpoint policy. Preserve `Vary: Origin` for caches and
check `Vary: Access-Control-Request-Method` on OPTIONS. When diagnosing an
unexpected method, test the actual response and its matching preflight.

Configure serialized origins without user information, query strings or fragments.
A wildcard surrounded by whitespace still counts as a wildcard when checking
credentials.

## Defaults

Default allowed request headers include:

- `Authorization`
- `Content-Type`
- `Idempotency-Key`
- `If-Match`
- `If-None-Match`
- `X-Request-ID`
- `X-WP-Nonce`

Default exposed response headers include `ETag`, `Idempotency-Replayed`, `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`, and `X-Request-ID`.

Add `Retry-After` to `exposedHeaders` if browser JavaScript must read it from a `429` response.

## Validation and security

`CorsPolicy` validates configured origins, methods, request header names, response header names, and non-negative max age. Invalid tokens or header-injection characters throw during construction.

Never combine wildcard origin with credentials:

```php
// Throws InvalidArgumentException.
new CorsPolicy(['*'], allowCredentials: true);
```

Use `*` only for a non-credentialed public API. With credentials, list exact `http`/`https` origins. CORS is a browser policy, not authentication or CSRF protection; keep auth/nonce/signature middleware in place.

`rejectDisallowedOrigins: false` omits CORS headers for a disallowed origin instead of returning 403. Use that only when non-browser callers should continue and browsers should enforce the denial by absence of headers.

## Smoke checks

```bash
curl -i -X OPTIONS 'https://example.com/wp-json/myapp/v1/account' \
  -H 'Origin: https://app.example.com' \
  -H 'Access-Control-Request-Method: PATCH' \
  -H 'Access-Control-Request-Headers: Authorization, Content-Type, If-Match'
```

Verify:

- allowed origin gets `204` and only configured CORS headers;
- denied origin gets 403 or no CORS headers according to policy;
- credentials never appear with `Access-Control-Allow-Origin: *`;
- normal success and error responses get the same authoritative allow-origin policy;
- WordPress core does not leave a second/conflicting allow-origin header.

## Related skills

- Use `br-routes` for raw OPTIONS access intent.
- Use `br-auth-middleware` for identity; CORS does not authenticate.
- Use `br-etag-cache` and `br-rate-limiting` when exposing their headers to browser code.

## References

- Verified source paths:
  - `src/Middleware/Cors/CorsMiddleware.php`
  - `src/Middleware/Cors/CorsPolicy.php`
  - `src/Middleware/Cors/WordPressCorsBridge.php`
  - `src/Middleware/WordPressRouteMiddlewareInterface.php`
