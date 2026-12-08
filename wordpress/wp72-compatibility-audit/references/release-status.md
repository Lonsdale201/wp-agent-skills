# WordPress 7.2 release evidence

The original integration checks used [7.2-RC5](https://wordpress.org/wordpress-7.2-RC5.zip). The [final 7.2 archive](https://wordpress.org/wordpress-7.2.zip) was published on December 8, 2026. Its SHA-256 is `1c2cc8b25bf47aedc0bf5efcdd3188280cadab326ef40f2f90f84940517889a7`.

## Avoid outdated assumptions

| Claim | Candidate finding |
|---|---|
| wp_kses is removed | False: keep its public entry points. The implementation changes. |
| Legacy KSES is active because the function passes true to its filter | False after normal bootstrap: default-filters.php registers __return_false. |
| The HTML API alone sanitizes HTML | False: use a sanitization policy through KSES. |
| load-scripts/load-styles still concatenate with a deprecation notice | False: both respond 410 without bootstrapping WordPress. |
| 7.2 includes jQuery 4 | False: the tested scripts are jQuery 3.7.1 and Migrate 3.6.0. |
| The Secrets API ships in 7.2 | Reverted on 2026-11-17; wp_set_secret and WP_Secret are absent in the tested build. |
| asDangerousHTML makes user HTML safe | False: branding does not sanitize. |
| A capability-filtered ability discovery result proves execution permission | False: object/input-dependent checks still apply. |
| All media uploads now run in the browser | False: browser, device, isolation, screen and file gates retain classic paths. |

Do not migrate credentials to the reverted Secrets API or add its key/drop-in
configuration as a 7.2 prerequisite. A site that tested an earlier beta needs a
separate recovery plan with its original data and keys preserved; this package
does not automate credential recovery.

## What changed after RC5

Comparing the two release archives found three changed files: the core version file, the bundled Akismet readme, and `wp-includes/kses.php`. The final KSES parser revised character-reference normalization and handling of leading newlines. On a bootstrapped 7.2 site, `wp_kses()` preserved `&#91;title&#93;` and `Fish &amp; Chips` in text and removed fallback text from an explicitly allowed iframe.

The earlier PHP, REST, HTTP, browser and multisite checks retain their original build labels. For a compatibility report, rerun the integrations your project uses on its exact target build.

## Sources

- [Release archive](https://wordpress.org/download/releases/)
- [RC5 changes and testing instructions](https://make.wordpress.org/core/2026/12/04/wordpress-7-2-release-candidate-5/)
- [Release schedule](https://make.wordpress.org/core/7-2/)
- [Secrets API withdrawal notice](https://make.wordpress.org/core/2026/11/11/the-secrets-api-in-wordpress-7-2/)
- [Withdrawal changeset](https://core.trac.wordpress.org/changeset/65538)
