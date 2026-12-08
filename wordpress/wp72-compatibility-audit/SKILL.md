---
name: wp72-compatibility-audit
description: >-
  Audits a plugin or theme for WordPress 7.2 compatibility. Use for a 7.2 upgrade or a developer migration review spanning assets, KSES, Abilities, REST, Interactivity, media, editor styles, admin icons, rewrites or platform changes. Records exact build evidence and separates shipped features from reverted proposals.
metadata:
  wp-skills-author: "Soczó Kristóf"
  wp-skills-contact: "https://github.com/Lonsdale201"
  wp-skills-plugin: "wordpress"
  wp-skills-plugin-version-tested: "7.2-RC5"
  wp-skills-wp-version-tested: "7.2-RC5"
  wp-skills-php-min: "7.4"
  wp-skills-last-updated: "2026-12-08"
---

# WordPress 7.2 compatibility audit

Use this workflow for the 7.2 release line. Check the target
plugin's actual integrations and minimum supported version.

## Identify the target build

1. Download the target 7.2 release from the official [release archive](https://wordpress.org/download/releases/). Use the [nightly page](https://wordpress.org/download/nightly/) only for an explicitly requested development build.
2. Record the archive URL, retrieval date, SHA-256, running `wp core version`,
   PHP/database/browser versions and whether Gutenberg is active.
3. Read [coverage.md](references/coverage.md) for the developer change map and
   [release-status.md](references/release-status.md) for the RC5-to-final comparison.
   Recheck the upstream notes when the target version changes.
4. Exercise the relevant integration paths in a disposable site. Preserve real
   site data.

## Route by affected code

| Signals in the project | Read |
|---|---|
| Asset URL assembly, concatenation, jQuery warnings | [asset loading](../wp72-asset-loading/SKILL.md) |
| HTML allowlists, KSES filters, parser comparisons | [KSES sanitization and parser selection](../wp-html-api/references/wordpress-7-2-html-kses.md) |
| Ability permissions, schema coercion, custom transports | [permissions, prepared input and JSON output](../wp-abilities-api/references/wordpress-7-2-abilities-api.md) |
| Revision metadata, comments collection, CORS | [revision metadata, comment status and CORS](../wp-rest-api/references/wordpress-7-2-rest-api.md) |
| Interactive directives, stores, router navigation | [HTML branding, directives and router state](../wp-interactivity-api/references/wordpress-7-2-interactivity-api.md) |
| Components, Emotion, inspector controls, responsive styles | [editor menus and styling controls](../wp-editor-components/references/wordpress-7-2-editor-styles.md) |
| Server-defined DataViews/DataForm fields and actions | [server-defined Entity Fields and Actions](../wp-dataviews-dataform/references/wordpress-7-2-entity-fields-actions.md) |
| Media frame, upload hooks, client-generated sub-sizes | [upload eligibility, isolation and quotas](../wp-client-side-media-processing/references/wordpress-7-2-media-processing.md) |
| Toolbar/menu SVGs, Dashicons overrides, color schemes | [admin menu and toolbar icons](../wp-svg-icon-api/references/wordpress-7-2-admin-icons.md) |
| Random redirects, SQL modes, site meta, application passwords | [platform changes](references/platform-compatibility.md) |

Only load the relevant guides. Start from the plugin's entry points, hooks,
bundled assets and minimum supported WordPress version. Use available language
services for JavaScript symbols and references.

## Exercise the actual integration

- Capture a stable-version baseline before upgrading.
- Test each relevant admin/frontend path, privileged and denied users, saved
  data, reloads and the browser console/network log.
- Test the site's real editor configuration: iframe, classic editor and
  Gutenberg can change which paths run.
- Use synthetic data and local notification interception. A return value alone
  does not prove browser behavior, delivery or remote integrations.
- Treat an API missing from an older documentation index as unverified; inspect
  the target build source before calling it nonexistent.
- Keep source, PHP/REST runtime, HTTP and browser evidence separate. A skipped
  check remains uncovered.

## Report

For each issue, record: project file/line, trigger, observed behavior, expected
core contract, smallest compatible fix, regression check and evidence type.
Grade crashes, unsafe input handling and lost data as high priority; broken
interaction/layout as medium unless it blocks an essential task.

Close with the exact tested build and outstanding configurations. Do not claim
final 7.2 support, a full WCAG audit or every browser from a nightly smoke run.

## References

- [7.2 Field Guide](https://make.wordpress.org/core/2026/11/20/wordpress-7-2-field-guide/)
- [7.2 release schedule](https://make.wordpress.org/core/7-2/)
- [Change coverage](references/coverage.md)
- [Release evidence](references/release-status.md)
