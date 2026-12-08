# WordPress 7.2 developer coverage map

Read the note for the surface being changed, then inspect the target build.
This map covers developer-facing changes rather than reproducing every bug ticket.
Use the integration checks below to verify the affected paths in the target site.

| Official note / change family | Skill | Required integration evidence |
|---|---|---|
| [Asset concatenation retirement](https://core.trac.wordpress.org/ticket/57548) | [wp72-asset-loading](../../wp72-asset-loading/SKILL.md) | Old endpoints 410; own admin/iframe assets load independently |
| [jQuery preparation](https://make.wordpress.org/core/2026/11/17/preparing-for-jquery-4-with-wordpress-7-2/) | [wp72-asset-loading](../../wp72-asset-loading/SKILL.md) | Runtime versions, exercised interactions and Migrate call stacks |
| [KSES rewrite](https://core.trac.wordpress.org/ticket/66208) | [wp-html-api](../../wp-html-api/references/wordpress-7-2-html-kses.md) | Effective bootstrap filter, HTML API versus legacy corpus |
| [Abilities](https://make.wordpress.org/core/2026/11/19/abilities-api-updates-in-wordpress-7-2/) | [wp-abilities-api](../../wp-abilities-api/references/wordpress-7-2-abilities-api.md) | Capability denial, prepared inputs, PHP/REST parity and JSON shape |
| [REST changes](https://make.wordpress.org/core/2026/11/17/rest-api-changes-in-wordpress-7-2/) | [wp-rest-api](../../wp-rest-api/references/wordpress-7-2-rest-api.md) | Revision schema/data, comments authorization and actual CORS headers |
| [Interactivity](https://make.wordpress.org/core/2026/11/17/changes-to-the-interactivity-api-in-wordpress-7-2/) | [wp-interactivity-api](../../wp-interactivity-api/references/wordpress-7-2-interactivity-api.md) | SSR/hydration, trusted HTML, expired directives and navigation |
| [Media](https://make.wordpress.org/core/2026/11/17/media-changes-in-wordpress-7-2/) | [wp-client-side-media-processing](../../wp-client-side-media-processing/references/wordpress-7-2-media-processing.md) | Upload/sideload/finalize requests, isolation and fallback |
| [Admin SVG icons](https://make.wordpress.org/core/2026/11/05/svg-icons-in-the-admin-bar-and-menu-in-wordpress-7-2/) | [wp-svg-icon-api](../../wp-svg-icon-api/references/wordpress-7-2-admin-icons.md) | Rendered toolbar/menu SVG, custom scheme and responsive states |
| [Text shadow](https://make.wordpress.org/core/2026/11/11/new-block-support-in-wordpress-7-2-text-shadow/) | [wp-editor-components](../../wp-editor-components/references/wordpress-7-2-editor-styles.md) | Metadata support, generated CSS and saved editor/frontend output |
| [Editor menus](https://make.wordpress.org/core/2026/11/11/editor-the-options-and-view-menus-now-use-the-new-menu-component/) | [wp-editor-components](../../wp-editor-components/references/wordpress-7-2-editor-styles.md) | Existing Slot/Fill, new menu location and keyboard behavior |
| [Editor components](https://make.wordpress.org/core/2026/11/10/editor-components-updates-in-wordpress-7-2/) | [wp-editor-components](../../wp-editor-components/references/wordpress-7-2-editor-styles.md) | Palette roles, consumer styling and cross-document caches |
| [CSS Module collisions](https://make.wordpress.org/core/2026/11/16/update-bundled-wordpress-packages-and-wordpress-build-to-fix-css-module-class-name-collisions/) | [wp-editor-components](../../wp-editor-components/references/wordpress-7-2-editor-styles.md) | Actual bundled versions, rebuilt output and coexisting copies |
| [Style-state controls](https://make.wordpress.org/core/2026/11/18/api-for-style-state-aware-block-styling-controls/) | [wp-editor-components](../../wp-editor-components/references/wordpress-7-2-editor-styles.md) | State-specific updates preserve unrelated declarations |
| [Miscellaneous editor](https://make.wordpress.org/core/2026/11/18/miscellaneous-editor-changes-in-wordpress-7-2/) | [wp-editor-components](../../wp-editor-components/references/wordpress-7-2-editor-styles.md) | Removed group prop, stylesheet imports and subscription behavior |
| [Random redirects](https://make.wordpress.org/core/2026/11/05/your-content-is-going-to-get-more-random/) | [Platform changes](platform-compatibility.md) | Eligibility, redirect destination, filters and empty results |
| [SQL mode](https://make.wordpress.org/core/2026/10/09/no_backslash_escapes-sql-mode-is-now-turned-off-by-default-in-wordpress-7-2/) | [Platform changes](platform-compatibility.md) | Session versus server mode, escaped-value round trip |
| [Miscellaneous core](https://make.wordpress.org/core/2026/11/19/miscellaneous-developer-changes-in-wordpress-7-2/) | [Platform changes](platform-compatibility.md), [wp-svg-icon-api](../../wp-svg-icon-api/references/wordpress-7-2-admin-icons.md), [wp72-asset-loading](../../wp72-asset-loading/SKILL.md) | Slashing/mail, multisite meta, local debug, VCS checkout, menus and compression |
| [Secrets API withdrawal](https://make.wordpress.org/core/2026/11/11/the-secrets-api-in-wordpress-7-2/) | [Release evidence](release-status.md) | Negative availability check; preserve old beta data |

## Additional changelog triage

The Field Guide now links the [Entity Fields and Actions migration](https://make.wordpress.org/core/2026/11/24/extending-the-inspector-and-site-editor-screens-in-wordpress-7-2/),
the [DataForm inspector changes](https://make.wordpress.org/core/2026/11/24/the-editor-inspector-is-now-built-with-dataform/)
and the [core read abilities](https://make.wordpress.org/core/2026/11/24/core-abilities-for-content-users-and-settings-in-wordpress-7-2/).
See [server-defined fields and actions](../../wp-dataviews-dataform/references/wordpress-7-2-entity-fields-actions.md). Check the editor field after registration, rendering, saving and reloading.
The focused ability and platform references also cover the embedding builder
and translation-update selection.

Use the [7.2 closed-ticket milestone](https://core.trac.wordpress.org/query?milestone=7.2&status=closed)
and the [official Gutenberg repository](https://github.com/WordPress/gutenberg)
for the target plugin's subsystems. The Field Guide describes editor changes from
Gutenberg 23.7 through 24.3; do not equate a later Gutenberg plugin release with
the bundled editor.

For library, accessibility, PHP and performance fixes, inspect the actual source
and dependency manifest in the target build. Exercise only relevant integrations and
name any untested PHP/device/cache topology. A changelog mention is not proof of a
new public extension API. Avoid adding generic duplicate skills for bug fixes.

Source anchors: wp-includes/version.php, script-loader.php, json-schema.php,
abilities-api/, interactivity-api/, media.php, icons.php, kses.php,
default-filters.php, class-wp-post-type.php, class-wpdb.php and the REST controllers.
