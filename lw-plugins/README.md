# LW plugin skills

Choose a task below. Each skill targets the release in its metadata. The [validation notes](#validation-notes) describe what was exercised on WordPress 7.2.

| Skill | Use it to |
|---|---|
| [lw-cookie-consent-integration](lw-cookie-consent-integration/SKILL.md) | Integrate consent, blocking, retention and cookie declarations. |
| [lw-pixel-consent-events](lw-pixel-consent-events/SKILL.md) | Trace browser events, consent sources, GA4 and Google Ads. |
| [lw-pixel-server-conversions](lw-pixel-server-conversions/SKILL.md) | Reconcile checkout consent, server delivery, retries and purchase deduplication. |
| [lw-img-operations-integration](lw-img-operations-integration/SKILL.md) | Operate HelloImg, bulk optimization, backups, restore and smart crop. |
| [lw-img-browser-uploads](lw-img-browser-uploads/SKILL.md) | Check WordPress 7.2 main uploads, excluded files, sideloads and finalization. |
| [lw-migration-backup-restore](lw-migration-backup-restore/SKILL.md) | Rehearse .wpress export and recovery, schedules and transfers. |
| [lw-site-manager-overview](lw-site-manager-overview/SKILL.md) | Discover abilities, select REST methods and confirm sensitive WooCommerce writes. |
| [lw-site-manager-extend-abilities](lw-site-manager-extend-abilities/SKILL.md) | Register companion abilities with permission checks and explicit MCP exposure. |
| [lw-seo-content-metadata](lw-seo-content-metadata/SKILL.md) | Integrate templates, metadata, breadcrumbs and WooCommerce schema. |
| [lw-seo-machine-readable-content](lw-seo-machine-readable-content/SKILL.md) | Test XML, robots, llms.txt, Markdown and Content Signals. |
| [lw-seo-automation-compatibility](lw-seo-automation-compatibility/SKILL.md) | Operate the CLI and six abilities and check REST object visibility. |
| [lw-lms-backend-extend](lw-lms-backend-extend/SKILL.md) | Extend access, progress, grants, file handling and privacy cleanup. |
| [lw-lms-rest-frontend](lw-lms-rest-frontend/SKILL.md) | Build learner views with password handling, locks and signed downloads. |
| [lw-lms-drip-progression](lw-lms-drip-progression/SKILL.md) | Diagnose linear and scheduled access using the site timezone. |
| [lw-lms-quiz-integration](lw-lms-quiz-integration/SKILL.md) | Handle quiz IDs, scoring, attempts and completion gates. |
| [lw-lms-wp-cli-operations](lw-lms-wp-cli-operations/SKILL.md) | Manage courses, lessons, enrollment, quizzes and drip from WP-CLI. |
| [lw-lms-abilities](lw-lms-abilities/SKILL.md) | Use the five administrative LMS abilities with or without Site Manager. |
| [lw-lms-learndash-migration](lw-lms-learndash-migration/SKILL.md) | Rehearse the LearnDash course and lesson import and check exclusions. |
| [lw-firewall-rate-limit-worker](lw-firewall-rate-limit-worker/SKILL.md) | Review the early worker, WooCommerce classification, visitor cookies and limits. |
| [lw-firewall-registration-guard](lw-firewall-registration-guard/SKILL.md) | Validate classic and JSON registrations and consume proofs once. |
| [lw-firewall-password-reset-protection](lw-firewall-password-reset-protection/SKILL.md) | Distinguish proof coverage and IP, account and global budgets. |
| [lw-firewall-management-abilities](lw-firewall-management-abilities/SKILL.md) | Manage settings, CLI, automatic bans and the five Site Manager abilities. |
| [lw-firewall-custom-form-adapter](lw-firewall-custom-form-adapter/SKILL.md) | Design a separate proof and rate policy for an unsupported form. |
| [lw-elallas-integration](lw-elallas-integration/SKILL.md) | Integrate withdrawal cases and distinguish recorded refunds from settlement. |

## Validation notes

On 2026-12-12 all nine published plugin packages were activated together on WordPress 7.2, PHP 8.3.37, MariaDB 10.11 and WooCommerce 11.3.2. The package hashes matched the SHA-256 digests on the linked releases. These are targeted checks. Rehearse operations on a disposable copy before changing a live site.

| Release | Observed behavior |
|---|---|
| [lw-cookie 1.9.19](https://github.com/lwplugins/lw-cookie/releases/tag/v1.9.19) | Four abilities registered. The retention key was readable and rejected on write through the ability. |
| [lw-pixel 1.5.7](https://github.com/lwplugins/lw-pixel/releases/tag/v1.5.7) | Observed GA4 loader initiation after consent. Exercised denial, success, a zero-value rejection and a server error with simulated Meta responses. |
| [lw-img 2.0.7](https://github.com/lwplugins/lw-img/releases/tag/v2.0.7) | Verified bytes and MIME for two browser uploads and seven sizes each. Used a simulated WebP provider response. |
| [lw-migration 1.0.3](https://github.com/lwplugins/lw-migration/releases/tag/v1.0.3) | Exported and inspected a gzip archive, restored a test option and verified the pre-import database backup. |
| [lw-site-manager 1.6.4](https://github.com/lwplugins/lw-site-manager/releases/tag/v1.6.4) | Counted 190 registrations with WooCommerce and 106 without. Checked GET and POST on check-updates. |
| [lw-seo 1.9.9](https://github.com/lwplugins/lw-seo/releases/tag/v1.9.9) | Checked anonymous and editor access to draft metadata and a partial settings update. |
| [lw-lms 2.0.5](https://github.com/lwplugins/lw-lms/releases/tag/v2.0.5) | Checked a protected course as a visitor and editor, a site-local time conversion and five abilities. |
| [lw-firewall 1.9.4](https://github.com/lwplugins/lw-firewall/releases/tag/v1.9.4) | Checked worker installation, CLI, shop argument classification, proof age, single use and malformed CIDR rejection. |
| [elallas-for-woo 1.2.1](https://github.com/uptools-io/elallas-for-woo/releases/tag/v1.2.1) | Verified registration of the two guarantee shortcodes and four abilities. Checked refund handling in source. |

Live provider delivery, remote transfers, multisite recovery, live payments, third-party LMS imports and an authenticated external MCP session were outside these checks.
