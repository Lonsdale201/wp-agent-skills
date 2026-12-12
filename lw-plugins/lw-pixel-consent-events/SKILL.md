---
name: lw-pixel-consent-events
description: >-
  Configure or debug LW Pixel browser events, consent sources, LW Cookie, WP Consent API, GA4, Google Ads labels, Google Tag Manager and missing or duplicate PageView or Lead events. Use for lw_pixel_options, lw-pixel-data, consent_required and pre-consent tag loading.
metadata:
  wp-skills-author: "Soczó Kristóf"
  wp-skills-contact: "mailto:lonsdale201@hotmail.com"
  wp-skills-plugin: "lw-pixel"
  wp-skills-plugin-version-tested: "1.5.7"
  wp-skills-wp-version-tested: "7.2"
  wp-skills-php-min: "8.0"
  wp-skills-last-updated: "2026-12-12"
---

# LW Pixel browser events and consent

LW Pixel 1.5.7 requires WordPress 6.6+ and PHP 8.0+. Start with `wp lw-pixel status` and `wp lw-pixel list`. A configured browser pixel does not establish server delivery. For orders see [server conversions](../lw-pixel-server-conversions/SKILL.md).

## Find the active consent source

Inspect the JSON element `#lw-pixel-data` on a logged-out page. Administrators are excluded by default. Check `consentSource`, `consentNeeded`, `categories`, `pixels` and the names of queued `events`. Avoid recording visitor parameters. Events added after the head can appear in `#lw-pixel-late`.

| Source selection in order | Integration rule |
|---|---|
| LW Cookie category filter present | Read the site's choice via `lw_cookie_is_category_allowed`. See [LW Cookie](../lw-cookie-consent-integration/SKILL.md). |
| WP Consent API version constant and function present | Analytics maps to `statistics`. Functional and marketing retain their names. Required consent with an empty reported consent type denies access. |
| Custom `lw_pixel_is_category_allowed` filter | Supply a boolean decision for each category. This PHP path does not provide a built-in live browser bridge. Test cache behavior across visitors. |
| No source | `consent_required` defaults off. Turn on **Track only with consent** for a deny fallback on categorized pixels. Check for the client source `deny`. |

`lw_pixel_consent_source` can override detection. Inspect it before assuming a second banner takes priority. Necessary and uncategorized cases need separate review. By default GA4 and Bing use analytics, Meta and Google Ads use marketing, and GTM maps to functional through `consent_unclassified_pixels`. Check Barion base loading separately (`barion_base_without_consent`).

## Diagnose the event

1. Choose one event and one provider. Check the event toggle, the provider ID and the event's `mapped` payload. Confirm the runtime loaded and check the console. A queued event can still be suppressed.
2. With Google Consent Mode enabled, `google_tag_before_consent` plus a configured GA4 or Ads tag can exempt `googletagmanager.com` through `lw_cookie_exempt_hosts`. A script request alone says nothing about consent to write cookies. Check storage and requests separately. Review `lw_pixel_consent_mode_active` for custom banners.
3. For duplicated GA4 page views compare LW Pixel, GTM and theme tags. Since 1.5.2 LW Pixel suppresses the automatic GA4 page view. For Google Ads use the purchase label for purchases and one `EventName=label` line per other conversion in `gads_conversion_events`, for example `Lead=DemoLabel`. Test successful form submission separately from a click.
4. Verify a fresh visit, reject, grant, withdraw and reload on a cached and uncached page. In a WordPress 7.2 browser smoke test with LW Cookie 1.9.19, a test GA4 ID and the early tag option off, PageView was queued and no Google loader request was observed before consent. Accept All produced one intercepted loader request. This checks initiation only.

## Extend event handling

| Hook | Arguments | Check |
|---|---|---|
| `lw_pixel_event_should_fire` | enabled, event name | Preserve a disabled setting when adding a restriction. |
| `lw_pixel_event_params` | parameters, event name | Return an array and keep personal information out of generic event fields. |
| `lw_pixel_pixel_enabled` | enabled, pixel ID | Target only the intended provider. |
| `lw_pixel_resolve_events` | events | Preserve unrelated event registrations. |
| `lw_pixel_register_pixels` | pixel manager | Registration action. Verify a matching browser loader separately. |

Without a consent plugin or custom filter, a GA4 permission check returned true with `consent_required` off. With it on, the same check returned false and the client source was `deny`.

## Automation

With Site Manager, inspect `lw-pixel/list-pixels`, `lw-pixel/get-options` and `lw-pixel/set-options`. All use the manage-options permission callback. Submit a narrow `options` object, read it back and keep credentials out of exports. On the test site anonymous get-options failed and the administrator received options.

## Sources

[Consent logic](https://github.com/lwplugins/lw-pixel/tree/v1.5.7/includes/Consent), [event handling](https://github.com/lwplugins/lw-pixel/tree/v1.5.7/includes/Events) and [release notes](https://github.com/lwplugins/lw-pixel/blob/v1.5.7/CHANGELOG.md).
