---
name: lw-seo-automation-compatibility
description: >-
  Automate or review LW SEO 1.9.x through WP-CLI, public REST, WordPress
  Abilities, and LW Site Manager MCP, and verify compatibility with LW Cookie
  1.9.x and headless LW LMS 2.0.x. Use when calling `wp lw-seo`, `lw-seo/*`
  abilities, `/wp-json/lw-seo/v1`, Site Manager discovery, SEO option or meta
  writes, or diagnosing cross-plugin privacy and exposure boundaries.
metadata:
  wp-skills-author: "Soczó Kristóf"
  wp-skills-contact: "https://github.com/Lonsdale201"
  wp-skills-plugin: "lw-seo"
  wp-skills-plugin-version-tested: "1.9.9"
  wp-skills-wp-version-tested: "7.2"
  wp-skills-php-min: "8.0"
  wp-skills-last-updated: "2026-12-12"
---

# LW SEO automation and compatibility

Choose the interface by audience. The `lw-seo/v1` namespace includes both public object reads and admin endpoints. `GET` and `POST` on `/admin/settings` require `manage_options`.

## Verified compatibility matrix

| Plugin | Verified version | Result |
|---|---:|---|
| LW SEO | 1.9.9 | anonymous draft meta returned 404, administrator received 200 |
| LW Cookie | 1.9.19 | separate consent options and abilities |
| LW LMS | 2.0.5 | separate learner API |
| LW Site Manager | 1.6.4 | six SEO abilities registered with MCP-public metadata |

Tested together on WordPress 7.2 with PHP 8.3.37. Check transport discovery separately.

## Use WP-CLI for deployment and operations

The main command groups are:

```text
wp lw-seo option get|set|list|reset
wp lw-seo sitemap info|flush
wp lw-seo llms info|preview|flush
wp lw-seo robots preview
wp lw-seo crawlers list
wp lw-seo redirect list|add|delete|import|export
wp help lw-seo migrate
wp help lw-seo not-found
wp help lw-seo indexnow
```

Migration accepts `rankmath`, `yoast`, `seopress` or `aioseo`. Preview redirect matches with `wp lw-seo redirect test "$url"` before replacing live rules.

`option set` uses the settings sanitizer. Boolean values accept explicit true/false forms; map options accept JSON objects. A map write replaces the whole map, while a dot path updates one member:

```bash
wp lw-seo option set sitemap_post_types.event true
wp lw-seo option set llms_txt_post_types.internal_doc false
```

Read current values before mutation and read them back afterward. `option reset`, redirect deletes, imports, and migrations require an explicit change window and backup.

## Use the six Site Manager abilities

| Ability | Permission | Purpose |
|---|---|---|
| `lw-seo/get-meta` | `edit_posts` plus target read access | read post or term SEO fields |
| `lw-seo/set-meta` | `edit_posts` plus target edit access | update supplied fields only |
| `lw-seo/get-content-signals` | `edit_posts` plus target read access | resolved signal map |
| `lw-seo/get-markdown` | `edit_posts` plus target read access | rendered Markdown |
| `lw-seo/get-options` | `manage_options` | global merged options |
| `lw-seo/set-options` | `manage_options` | patch known settings |

With Site Manager active, use `{"options":{"separator":"|"}}` as the ability input. Check `updated` and `skipped`. A mixed test updated `separator` and skipped the unknown key. An all-unknown patch returns `no_options` (400).

Direct PHP:

```php
$ability = function_exists( 'wp_get_ability' ) ? wp_get_ability( 'lw-seo/set-meta' ) : null;

if ( $ability ) {
	$result = $ability->execute(
		[
			'post_id' => $post_id,
			'meta'    => [
				'title'       => 'Release notes %%sep%% %%sitename%%',
				'description' => 'A concise release summary.',
				'ai_train'    => 'no',
			],
		]
	);
}
```

Unknown fields are ignored. Signal values are limited to `yes`, `no`, or empty. A Markdown override without `unfiltered_html` is preserved and reported in `skipped`.

## REST object visibility

Issue #18 was fixed in 1.7.5. Public post metadata, schema and breadcrumbs require a published, viewable object with no outstanding password challenge. Editors can access their targets. For nonpublished viewable posts check password state and `read_post`. Terms need a viewable taxonomy or `edit_term`. Author output requires public published content or `list_users`. Expect 404 for hidden objects.

Test an anonymous session without password cookies and an authorized editor separately. Keep privileged responses out of shared caches.

The sitemap, llms.txt, and Markdown eligibility layer already checks viewability and does not expose LW LMS's headless post types.

## LW Cookie compatibility

LW SEO's titles, metadata, JSON-LD, sitemap, llms, and Content Signals do not require consent. Do not delay SEO markup behind LW Cookie or classify it as analytics/marketing.

The two plugins share the LW Plugins admin hub but keep separate options, REST namespaces, and abilities. A frontend smoke should show both the SEO tags and `lw-cookie-notice` when the banner is enabled. An anonymous SEO page request should not gain a server-side consent cookie merely because LW SEO is active.

Content Signals describe allowed content use by agents. LW Cookie records a visitor's consent. Do not map one policy to the other.

## LW LMS compatibility

LW LMS 2.0.5 is backend-only. Its `course` and `lesson` post types are `public=false`, `publicly_queryable=false`, and `show_in_rest=true`. LW SEO correctly excludes them from public post type discovery, sitemap providers, llms sections, and Markdown URLs.

Use the LMS learner REST API for the course catalog and lesson content. Use `lw-lms/*` abilities for administrative automation. SEO meta can still be stored on those objects by an administrator, but there is no native public HTML page where LW SEO could render it.

LW LMS video consent is handled by its LW Cookie integration. It is independent of LW SEO and should not be implemented in an SEO hook.

## Verification sequence

1. Record exact versions and confirm the official release artifacts are active.
2. Run `wp lw-seo option list --format=json`, `sitemap info`, `llms info`, and `robots preview` without changing state.
3. Confirm all six `lw-seo/*` abilities are registered and carry MCP-public metadata.
4. Run a disposable ability write/read round trip on a public post, then delete the fixture.
5. Fetch the public page and check title, description, canonical, social tags, Content-Signal, Cookie banner, and Set-Cookie behavior.
6. Verify sitemap/llms collectors include the public fixture and exclude LMS course/lesson fixtures.
7. Check anonymous REST access to drafts, password-protected objects and headless content after upgrades.
8. Remove posts, terms, metadata, transients, temporary scripts, and application passwords created for the smoke.

## Cross-references

- Use `lw-seo-content-metadata` for title, description, canonical, schema, and storage contracts.
- Use `lw-seo-machine-readable-content` for sitemap, llms, Markdown, and Content Signals.
- Use `lw-site-manager-overview`, `lw-lms-abilities`, and `lw-cookie-consent-integration` for the companion surfaces.

## References

- Plugin repository: <https://github.com/lwplugins/lw-seo>
- WP-CLI guide: <https://github.com/lwplugins/lw-seo/blob/main/docs/cli.md>
- REST guide: <https://github.com/lwplugins/lw-seo/blob/main/docs/rest-api.md>
- Site Manager abilities: <https://github.com/lwplugins/lw-seo/blob/main/docs/site-manager-abilities.md>
- Public issue #18: <https://github.com/lwplugins/lw-seo/issues/18>
- WordPress Abilities API: <https://developer.wordpress.org/apis/abilities-api/>
- Verified source paths:
  - `includes/CLI/Bootstrap.php`
  - `includes/RestApi.php`
  - `includes/Integrations/SiteManager/Integration.php`
  - `includes/Integrations/SiteManager/SeoAbilities.php`
  - `includes/Integrations/SiteManager/SeoService.php`
