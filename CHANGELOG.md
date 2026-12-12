# Changelog

This collection is continuously evolving — entries are date-based, not version-tagged. New skills land when they're ready; updates go in when they cover real ground (a new release of an upstream plugin, a verified misconception, a corrected example).

## 2026-12-12 (LW plugins)

- Added LW Pixel guides for [browser consent and events](lw-plugins/lw-pixel-consent-events/SKILL.md) and [server conversions](lw-plugins/lw-pixel-server-conversions/SKILL.md), plus [LW Migration recovery](lw-plugins/lw-migration-backup-restore/SKILL.md) and [LW Image browser uploads](lw-plugins/lw-img-browser-uploads/SKILL.md).
- Updated 20 existing guides, including Firewall request handling, Site Manager permissions, SEO visibility, Cookie retention, LMS timing and Elállás refund recording. See the [release checks and limits](lw-plugins/README.md#validation-notes).

## 2026-12-09 (Better Route 2.2.0)

- Updated the [WooCommerce order](better-route/br-woo-routes/SKILL.md) and [migration](better-route/br-install-and-migrate/SKILL.md) skills for line-item display, raw and hidden metadata, order type restrictions and explicit checkout draft queries.

## 2026-12-09 (Better Route 2.1.0)

- Added [Store API cart extensions](better-route/br-store-api-cart/SKILL.md) for shopper-visible fields and optional cart updates.
- Updated the route, CORS, WooCommerce merchant route and migration skills for WordPress 7.2 response processing, CORS method filtering and payment-completion errors.

## 2026-12-08 (WordPress 7.2 skills)

- Moved all eleven [7.2 migration topics](wordpress/README.md#wordpress-72-migrations) into the WordPress domain. Eight now extend their existing API skills. The compatibility audit includes platform changes, and asset loading retains its own skill.
- Updated the KSES guidance for the final release and documented the differences from RC5 in the [release evidence](wordpress/wp72-compatibility-audit/references/release-status.md).

## 2026-12-07 (WordPress 7.2 RC5 skill updates)

- Updated the eleven [WordPress 7.2 migration guides](wordpress/README.md#wordpress-72-migrations) for RC5.
- Clarified when abilities revalidate sanitized input, how custom fields appear
  in the DataForm inspector, and where the editor gets its fallback styles.
- Updated migration guidance for KSES iframe fallback text, REST note threads
  and CORS headers, random redirects, and deferred translation updates.

## 2026-11-20 (WordPress 7.2 prerelease developer migrations)

- Added eleven WordPress 7.2 migration skills and supporting references in
  `wordpress-72/`, kept separate from the stable WordPress domain until release.

## 2026-11-15 (WP-CLI 2.12 command contracts and bulk-data safety)

### Added

- Two `wp-cli-extending` references covering native command capabilities, metadata
  selection, serialization, cache/index behavior, resumability and verification.
- A standalone command example with explicit authorization, bounded integer input,
  side-effect-free preview, confirmation and machine-readable output.

### Changed

- Corrected argument types, repeated named options, global flag collisions,
  PHPDoc parser edge cases, programmatic synopsis and `runcommand()` contracts.
- Clarified native preview logging, the empty-value metadata deletion sentinel,
  serialized value versus array-key replacement, and API versus direct-SQL writes.
- Replaced unconditional cache-flush advice with measured runtime-cache guidance;
  marked the legacy cache helper as deprecated and documented the limits of
  checkpoints, locks and exactly-once claims.

### Verified

- Passed 33 checks in a disposable WordPress 7.1.3 / WP-CLI 2.12.0 / PHP 8.3.31 /
  MariaDB 10.11 installation with the default object cache.
- Validated the skill format, repository rules and generated index. PHP 7.4 is
  the sample syntax minimum; runtime coverage is PHP 8.3. Persistent cache,
  multisite and large-volume guarantees require separate tests.

## 2026-10-20 (Better Route 2.0 / PHP 8.3 and 1.1.3 security patch)

### Added

- `br-woo-analytics`: fixed read-only reports, native permissions, bounded queries,
  comparison windows, historical import readiness, decimal DTOs and OpenAPI helpers.
- `br-php83-upgrade`: runtime and Composer migration from 1.1.2 to 2.0, readonly
  compatibility, sensitive argument frames and custom implementation guidance.

### Changed

- Updated installation/migration, authentication, routes, Resource, errors, Woo CRUD
  and OpenAPI guidance from public source. Covered customer-role visibility,
  protected metadata, coupon management state and distinct PUT/PATCH operation IDs.
- Preserved older idempotency and authentication rollout requirements. Unchanged
  skills retain their previously tested version metadata.
- Updated ownership examples to use URL-capture IDs consistently; documented the
  1.1.3/2.0 fix and an explicit-policy workaround for older package installations.

## 2026-09-27 (Csomagpontok és Címkék 4.2.8 and Számlázz.hu recheck)

### Added

- New `csomagpontok-es-cimkek/` domain with three development skills for Csomagpontok és Címkék WooCommerce-hez 4.2.8.
- `vp-woo-pont-checkout-order-data`: classic checkout and Checkout Blocks, the `vp-woo-pont-picker` Store API namespace, session/user/order storage, provider-to-carrier normalization, point-derived shipping addresses, pricing filters, and HPOS-safe programmatic assignment.
- `vp-woo-pont-shipping-labels`: the normalized label payload and filter timing, explicit external-side-effect and permission gates, parcel metadata, label lifecycle hooks, PDF links, remote void versus local clear semantics, and Számlázz.hu invoice references. Ordinary carrier API labels are marked PRO; Kvikk's separately configured path is identified explicitly.
- `vp-woo-pont-tracking-automations`: PRO tracking meta, Action Scheduler hook/group, provider event semantics, status and email gates, tokenized customer tracking pages, idempotent consumers, and the bundled PRO Számlázz.hu mark-as-paid bridge.

### Changed

- Rechecked both existing Számlázz.hu skills against the unchanged official 6.2.2 source and WooCommerce 11.1.2. All documented `wc_szamlazz_*` identifiers remain present; tested-version metadata and the public maintainer contact were refreshed, and source references are now plugin-root-relative.

### Verified

- Both installed plugins were already current according to the WordPress.org API: Integration for Szamlazz.hu & WooCommerce 6.2.2 and Csomagpontok és Címkék WooCommerce-hez 4.2.8.
- Exact SHA-256 inventories matched the official release packages: all 125 Számlázz.hu files and all 991 Csomagpontok files were identical to the installed copies.
- On WordPress 7.1.2 and WooCommerce 11.1.2, a disposable order smoke verified HPOS-safe pickup metadata, `gls_locker` to `gls` carrier normalization, the neutral label-data contract, and cleanup of the fixture order.
- The test installation had Csomagpontok PRO disabled. Label-generation and tracking code paths were source-verified without making carrier, shipment, invoice, or payment API calls.

## 2026-09-26 (LW SEO 1.7.4 compatibility and automation)

### Added

- `lw-plugins/lw-seo-content-metadata`: titles, descriptions, canonical URLs, robots, Open Graph/Twitter metadata, schema, breadcrumbs, template variables, `_lw_seo_*` storage, restriction filters, and custom content type boundaries.
- `lw-plugins/lw-seo-machine-readable-content`: XML sitemap, virtual robots.txt additions, llms.txt, llms-full.txt, Markdown negotiation, Content Signals, AI crawler rules, shared eligibility, cache invalidation, and extension hooks.
- `lw-plugins/lw-seo-automation-compatibility`: WP-CLI, public REST, the five `lw-seo/*` abilities, MCP discovery, and verified LW Cookie/LW LMS/LW Site Manager interoperability.

### Changed

- Updated `lw-cookie-consent-integration` to 1.8.3: the optional `youtube-nocookie.com` exemption, full sanitized `set-options` coverage, rejected-key reporting, writable-key discovery, and MCP-public metadata.
- Updated `lw-lms-abilities` to 2.0.1 with explicit MCP-public metadata for all five `lw-lms/*` abilities.
- Updated the LW Site Manager overview and ability-extension skills to 1.5.1 and its documented foreign-namespace MCP opt-in contract.

### Verified

- Compared the official LW SEO 1.7.4 release asset with public source; all 196 shipped non-vendor files matched after line-ending normalization.
- Activated LW SEO 1.7.4 beside LW Cookie 1.8.3, LW LMS 2.0.1, and LW Site Manager 1.5.1 on WordPress 7.1.2 / PHP 8.3.30. All 14 companion abilities registered with MCP-public metadata and appeared in Site Manager discovery.
- A disposable write/read smoke confirmed SEO meta, Markdown, frontend title/description/social/canonical output, Content-Signal headers, Cookie banner coexistence, public sitemap/llms selection, and cleanup of all fixture posts and terms.
- Found a reproducible anonymous REST exposure for non-public LW LMS objects and private taxonomies. It is tracked in [lwplugins/lw-seo#18](https://github.com/lwplugins/lw-seo/issues/18); the new automation skill records the containment boundary until a fixed release is verified.

## 2026-09-26 (Advanced Custom Fields 6.8.10)

### Added

- New `acf/` domain with six development skills for ACF Free and ACF PRO: field-group ownership and registration, database storage and frontend rendering, relational fields, PRO complex fields, PRO options pages, and custom `acf_field` types.
- Explicit Free/PRO boundaries throughout. Repeater, Flexible Content, Gallery, Clone, Options Pages, and ACF Blocks are marked as PRO; the local-field API, Local JSON, relational fields, Group, value APIs, hooks, and the custom field-type base are marked as shared Free/PRO surfaces.
- A disposable WP-CLI smoke plugin that registers a local schema and verifies post, user, term, and custom-options storage; hidden field-key references; raw and formatted reads; HTML-safe reads; Relationship and Group values; PRO Repeater rows; and a custom JSON field type.

### Verified

- Grounded the skills against ACF Free 6.8.10 and ACF PRO 6.8.10 source on WordPress 7.1.2 and PHP 8.3.30.
- The same smoke suite passed 18 shared storage/formatting checks under ACF Free and all 22 checks under ACF PRO, then removed its posts, user, term, options, and temporary plugin files after each run.
- Confirmed that ACF writes a value row plus an underscore-prefixed field-key reference across post, user, term, and options storage; Repeater stores a parent row count plus flattened child rows; and custom `acf_field::update_value()` transformations are persisted and returned through `get_field()`.

## 2026-09-26 (LW LMS 2.0.0)

### Added

- `lw-plugins/lw-lms-drip-progression`: linear progression, course/section/lesson delay rules, learner course clocks, lock REST responses, exemptions, CLI diagnostics, and the `lw_lms_lesson_locks` extension contract.
- `lw-plugins/lw-lms-quiz-integration`: canonical quiz JSON, stable question/option IDs, learner submission and scoring, pass-gated completion, attempt history and limits, hooks, CLI operations, and admin result permissions.

### Changed

- Re-grounded all five existing LW LMS skills from 1.6.0 to 2.0.0 on WordPress 7.1.2, including PHP 8.0 requirements, React admin boundaries, Staff Access, privacy cleanup, WooCommerce lifecycle fixes, signed downloads, ready video HTML, additive REST payload filters, non-published course previews, and the complete quiz/drip command set.
- Corrected stored-access semantics: free-course catalog reads no longer lazily enroll, null-source grants deduplicate per source, and broad `revoke()` now revokes every active stored row.
- Removed the obsolete `lw_lms_settings_tabs` / `SettingsPage::get_settings_group()` recommendation and documented a separate companion settings screen instead.
- Updated Abilities guidance: progress read/write now requires `manage_lms` or `manage_options` and validates user, course, lesson, and lesson-course membership.

### Verified

- Compared the official 2.0.0 release asset with its public source; all 195 shipped non-vendor files matched after line-ending normalization.
- Ran disposable REST/CLI fixtures for scheduled lesson locks, public quiz answer stripping, quiz scoring, rate limiting, progress writes, and cleanup. The test user, posts, access, progress, completion, and quiz-attempt rows were removed with zero residue.
- Found a reproducible 2.0.0 timezone defect: on `Europe/Budapest`, a zero-delay `previous` rule remained schedule-locked for two hours because the site-local completion time was converted with the UTC offset twice. The new drip skill records the limitation pending an upstream fix.

## 2026-09-26 (LW Image 2.0.2)

### Added

- `lw-plugins/lw-img-operations-integration`: a source-grounded operations and integration reference for LW Image 2.0.2 covering the HelloImg upload pipeline, WebP/AVIF conversion, bounded bulk rollout, backups and restore, smart-crop credit planning, WP-CLI and environment diagnostics, pattern rules, public PHP hooks, admin REST boundaries, WordPress 7.1 browser uploads, old-image redirects, and uninstall persistence.
- Documented the read-only preflight and dry-run sequence before media mutations, plus the distinction between eligibility skips, unavailable API access, size-guard skips, conversion failures, stale cached URLs, and bulk-gate failures.
- Recorded the 2.0.2 machine-output edge case where an empty `wp lw-img leftovers --format=json` result prints a human success line instead of `[]`.
- Recorded the current automation boundary: version 2.0.2 has administrator-only application REST routes but no WordPress Abilities or LW Site Manager abilities.

### Verified

- Compared the public `main` source with a running 2.0.2 installation on WordPress 7.1.2; all shipped non-vendor files matched.
- Ran `wp lw-img status` and `wp lw-img doctor --format=json`; database, PHP, image editor, WebP support, filesystem, cron loopback, disk space, and old-image redirects passed. The test installation intentionally remains inactive until a HelloImg API key is configured.

## 2026-09-26 (LW Site Manager 1.5.0 and LW Cookie 1.8.2)

### Added

- `lw-plugins/lw-cookie-consent-integration`: a source-grounded LW Cookie 1.8.2 integration and operations reference covering consent filters and browser events, cache-safe custom embeds, independent script/content blocking, Service Worker and Google Consent Mode behavior, scanner and WP-CLI operations, multilingual settings, and the four `lw-cookie/*` Site Manager abilities.
- Documented the released behavior behind open issue #10: `youtube-nocookie.com/embed` is still classified as marketing and blocked before consent. The skill treats exemption as a pending product/legal decision rather than claiming that privacy-enhanced mode is automatically consent-free.
- Recorded two current automation boundaries: `lw-cookie/set-options` has a partial allowlist and bypasses the admin settings sanitizer, and the four foreign-namespace abilities set REST metadata but not `meta.mcp.public`, so Site Manager 1.5.0 does not expose them through MCP discovery by default.

### Changed

- Re-grounded `lw-site-manager-overview` from 1.1.22 to 1.5.0. It now covers the 167 operational abilities plus runtime skill abilities, the built-in Streamable HTTP MCP endpoint, default enablement and domain lock, administrator transport authorization, adapter-version conflict diagnostics, skill discovery, object-level authorization, meta guards, and the current error contract.
- Reworked `lw-site-manager-extend-abilities` around companion-owned namespaces, explicit REST/MCP exposure, target-object capability checks, truthful schemas and annotations, thin registrars, and `WP_Error` whole-operation failures. `AbstractAbilitiesRegistrar` is now identified as version-coupled internals rather than a required extension base.

## 2026-09-21 (Better Route 1.1.1)

### Changed

- Updated eight existing Better Route skills for the released 1.1.1 contracts; no duplicate skills or runtime reports were added.
- Added coordinated idempotency deployment/rollback guidance for namespace and URL key isolation, full retry-horizon reconciliation, and custom resolver responsibilities.
- Documented downstream native-user restoration, unmapped token isolation, replaced auth attributes, and the WordPress permission/response-filter/embedding boundaries.
- Corrected Woo order status/tax/payment ordering, address-only recalculation, transaction limits, opt-in idempotency, fractional quantity validation and number-typed OpenAPI schemas.
- Clarified independent Composer/API versions and the existing administrative CRUD scope; Store API work remains outside this release.

## 2026-09-21 (Subscriptions 9.2 compatibility and WooCommerce 11.1 coupons)

### Added

- `woocommerce/wcs-upgrade-compatibility`: a newly source-grounded WCS 9.2 upgrade workflow, full release impact map, deprecated settings API replacements, changed REST suspension field, per-product gifting migration, ownership and operation-specific nonces, APFS loading/plan identity, switching, renewal tax/discount checks, PayPal notification validation, and HPOS stale-save behavior. Internal settings classes are identified as implementation evidence, not recommended extension APIs.
- Original `Woo Skills Contract Smoke` example plugin for disposable local installations, with explicit WP-CLI execution, write opt-in and pinned Woo/WCS versions. Run reports and generated results stay outside the skill collection.

### Changed

- Rechecked the existing `wc-coupon-types-rules` and `wc-coupon-dynamic` skills against WooCommerce 11.1.1; no duplicate coupon skill was added.
- Added the six Woo 11.1 coupon restriction filters, their true-means-valid polarity, and the distinction between overriding a validator and changing product allocation.
- Documented the measured pending fee-only order trap: native coupon application can succeed and consume usage while allocating no discount. Monetary integrations must reject inapplicable orders before mutation and verify the realized amount.
- Corrected virtual entitlement validation to use the order customer rather than the current administrator/CLI actor.
- Replaced the late virtual snapshot repair with restoration during the first internal recalculation, plus separate historical property/rule snapshots. The smoke verifies individual line totals after application and after reload without a resolver.
- Clarified that historical coupon recalculation skips coupon-wide validation and that coupon-code existence checks do not provide atomic uniqueness.

## 2026-09-10 (collection trimmed)

Several skills have been removed from this repository, and they will not be coming back.
This was a deliberate decision, not a clean-up of stale material. The removal is complete:
the folders are gone from the tree and from the git history, `skills-index.json` no longer
lists them, and a fresh clone or a `scripts/sync-skills.sh` run will not fetch them. The
current folder layout and the index are the authoritative picture of what the collection
holds now. Thank you for your understanding.

## 2026-08-27 (lw-plugins: LW Firewall 1.5.4 re-grounding, password-reset + custom-form skills)

The three LW Firewall skills were still grounded on **v1.3.2**, and the plugin has since grown two
surfaces they never described: password-reset flood protection, and the question companion
developers actually keep asking — "can I point this firewall at *my* form?". All five skills in the
family are now verified against **LW Firewall 1.5.4** on **WordPress 7.1 / PHP 8.3** (plugin minimum
8.2), with the behaviours below re-checked in the running plugin rather than read off the changelog.

### Added — `lw-plugins/lw-firewall-password-reset-protection`

The reset guard hooks `lostpassword_post`, `lostpassword_form` and `allow_password_reset`, so it
covers core `wp-login.php` and WooCommerce's lost-password form alike — and a companion that ships
its own reset form gets none of it. The skill documents the **three counters and the order they are
actually evaluated in**: per-IP, then the site-wide `reset_all` budget, then the target account.
That order is load-bearing, and the skill states the consequence plainly — `reset_global_max` is
documented as "total reset emails per hour", but a **refused** request (failed proof token, or a
target already over its own limit) increments the same global counter without any email being sent,
so a distributed flood against one known account can exhaust the budget for **every** account until
the window rolls over. A companion form that adds its own reset path must not assume the global cap
means what its label says.

Also covered: the proof token and honeypot on the reset form, `ResetLimiter` verdicts and why
`ResetPenalty` deliberately refuses to ban the requester on a `global` or `user` verdict (on a
distributed flood the last submitter is as likely to be the real user as the attacker), the opt-in
`reset_block_admins` hardening — whose check is `administrator`-role-slug only, so multisite super
admins and custom administrative roles fall outside it — reset alerts, reset auto-ban, and the
`reset_*` option surface with `wp lw-firewall reset`. Ships an `agents/openai.yaml`.

### Added — `lw-plugins/lw-firewall-custom-form-adapter`

The skill exists to answer a request the plugin **cannot** currently satisfy, and to stop that
answer being improvised. LW Firewall 1.5.4 exposes **no generic "protect this form" API**: both
guards are built around fixed private field names and direct `$_POST` reads, the spam predicates are
private, and nothing accepts an input array or a `WP_REST_Request`. So the skill names exactly which
primitives may be reused — `RegisterToken`, `RateLimiter::is_allowed_key()`,
`lw_firewall_resolve_storage()` — and, more importantly, **where they stop**: the proof token signs
only a second-precision timestamp, so every render inside the same second produces a byte-identical
token (shared page caches hand one token to many visitors, and with single-use on, exactly one of
them wins); `$scope` only namespaces the replay key and is **not** part of the signed payload, so a
token issued by one form is not cryptographically bound to it; and the limiter lets a caller
override the count but not the window.

The adapter pattern therefore requires a developer-owned replay scope, a honeypot that must be
**present *and* empty** (the built-in check only rejects a non-empty value, so a bot that omits the
field entirely passes it), render-neutral token issue for REST/headless callers, `private, no-store`
on anonymous token responses, and an explicit fail-open/fail-closed decision for storage outages.
Two prohibitions are stated outright: do not log an arbitrary contact-form failure as a
`register_spam` event (it pollutes the shared ban store and the firewall log with the wrong reason),
and do not advertise a version-pinned adapter as a built-in LW feature.
`references/generic-form-guard-proposal.md` specifies the contract a first-class upstream form guard
would need — registry and policy, render-neutral issue, a versioned token payload binding form ID +
issued-at + a ≥128-bit random nonce, transport-neutral validation, structured verdicts, atomic
form-bound replay and rate limits, and a cache/outage contract — plus its acceptance tests. Ships an
`agents/openai.yaml`.

### Changed — three skills re-grounded from 1.3.2 to 1.5.4

`lw-firewall-rate-limit-worker`, `lw-firewall-registration-guard` and
`lw-firewall-management-abilities` were rewritten against 1.5.4 source: `wp-skills-php-min` 8.1 →
8.2, a new `wp-skills-wp-version-tested: 7.1`, refreshed descriptions, and `agents/openai.yaml`
prompts that describe auditing as well as building.

The substantive additions are the **verified current limitations** a companion has to design around,
each one confirmed against the running plugin:

- **Endpoint coverage is narrower than "REST is protected" suggests.** The worker classifies on
  substrings of the raw `REQUEST_URI`, and only `/wp-json/` counts — so a bare `/wp-json`,
  `?rest_route=/…`, a modified REST prefix, `admin-ajax.php`, webhooks and arbitrary pretty routes
  are **not** rate-limited at all. A route that needs a limit must protect itself with
  `RateLimiter::is_allowed_key()`.
- **The logged-in bucket is a cookie *shape* check, not authentication.** Any client can present a
  four-part `wordpress_logged_in_*` cookie and be routed into the separate, 10×-by-default REST/filter
  bucket. It is never a full exemption — every hard block and the login/xmlrpc/cron throttles still
  apply — but it must not be the only defence on an expensive public route.
- **`LW_FIREWALL_*` constants do not reach the early runtime.** They win on single-value
  `Options::get()` reads, but `Options::get_all()` — which the MU worker, the runtime hook bootstrap,
  the geo `.htaccess` sync and the CLI status all use — ignores them. The effective config is mixed,
  not simply "constants win", so a runbook must verify behaviour rather than trust a `define()`.
- **A written ban is not necessarily an enforced ban.** The worker reads the shared `ban_<ip>` key
  only when `auto_ban_enabled` or `login_limit_enabled` is on, while the registration and
  password-reset producers write that same key independently — and registration protection is on by
  default while both of those toggles are off. A `register_spam` ban can therefore be listed in the
  admin UI and still not block the next request, so no companion should promise site-wide blocking
  without testing the actual settings.
- **`AutoBanner::unban()` is not a full release.** It clears `ban_<ip>` and the six threshold
  counters including `rl_<ip>`, but not the `<reason>_<ip>` / `<reason>_li_<ip>` endpoint counters the
  worker actually checks, so a just-unbanned client can stay rate-limited until `rate_window`
  expires.

`lw-firewall-registration-guard` also gained
`references/registration-and-rest-integration.md` (transport-independent validator, REST route
shape, bootstrap response, route-local rate limit, required tests, source anchors) and a section
that states the token's real security meaning — an anti-automation signal, not a WordPress nonce and
not proof that a human filled the form, so CSRF and capability checks remain the caller's job.
`lw-firewall-management-abilities` picked up the administrator-alert baseline and password-reset
option surfaces, and notes that the Site Manager abilities sit behind the manager's
`can_manage_options` callback rather than a public `__return_true`.

Domain README gained the two new rows, refreshed the three existing ones and an intro paragraph
explaining the five-way split; root README domain row updated and skill counter 256 → 258;
`skills-index.json` regenerated.

## 2026-08-25 (fluentcrm: custom double opt-in signup forms + 3.1.13 re-grounding)

The domain covered the funnel chassis and the model layer, but had **no skill for the single most common FluentCRM integration**: a plugin that owns its own signup UI and hands the contact to FluentCRM. That gap has a specific, repeatable failure mode, so it gets a dedicated skill. Five existing skills were re-verified against **FluentCRM 3.1.13 / FluentCampaign Pro 3.1.13** on WordPress 7.1 at the same time.

### Added — `fluentcrm/fluentcrm-custom-optin-forms`

The load-bearing correction: **`FluentCrmApi('contacts')->createOrUpdate()` does not send a double opt-in email.** It stores the contact and syncs the supplied relations, and that is all — the canonical core flow is two deliberate calls, `createOrUpdate([... 'status' => 'pending'], false, false)` followed by `sendDoubleOptinEmail()` *only when the resulting status is actually `pending`*. Integrations that assume one call does both ship forms that silently never confirm anyone, or — worse — reach for `$forceUpdate = true` to make the form "work" and turn an anonymous endpoint into a way to resubscribe a suppressed address without proving mailbox control. FluentCRM already owns the tokenized confirmation URL, the public confirmation request, the `pending` → `subscribed` transition, funnel resumption and the system note; the skill says plainly not to build a second token, table, or confirmation route around that lifecycle. Double opt-in and the confirmation hook are **Free-core** features, so a signup integration must not require Pro for the base flow.

An **existing-contact status matrix** covers all seven statuses, because "create a contact" is the easy half and "this address is already here" is where policy lives: `pending` gets safe field updates and a resend request (core suppresses successful resends for 150 seconds), `subscribed` is never demoted or re-mailed by default, `transactional` may move to `pending` on explicit marketing consent, `unsubscribed` requires a deliberate re-consent flow through `updateStatus('pending')` and never a direct jump to subscribed, and `bounced` / `complained` / `spammed` stay suppressed in a normal public form pending an administrative remediation policy.

Two authorization traps get named directly. **List/tag IDs from request data are not an authorization boundary** — the sanitizer accepts names and slugs and may *create* missing definitions, and a numeric ID being well-formed proves nothing about whether the visitor may select it; resolve a server-owned choice map and verify the definitions exist. And **a REST `permission_callback` returning `true` can be correct** for an intentionally anonymous newsletter route while leaving the handler completely unsafe: a WordPress REST nonce does not authenticate a logged-out visitor, and core's 150-second guard is per existing contact after a successful send — it does nothing against an attacker submitting many *new* addresses. The endpoint section therefore requires strict field allowlists, per-IP and per-normalized-email throttling *before* contact creation, bounded request size and per-request work, honeypot / minimum-fill-time / CAPTCHA where abuse risk warrants, and generic responses that do not let the form enumerate who is already in the CRM.

Also verified in 3.1.13 source: the double opt-in sender selects list-specific settings from the contact's **latest list pivot row** (`created_at DESC, id DESC`), and re-attaching an already-attached list is a no-op that does *not* become latest again — so multi-list contacts can silently get a different template than a fresh signup, and the skill's advice is one explicit DOI-driving list per form with a global-settings fallback when precedence is ambiguous. Attach hooks fire immediately and do **not** wait for confirmation, so a "verified subscriber" tag belongs on `fluent_crm/subscriber_confirmed_via_double_optin` — scoped with a plugin-owned subscriber-meta marker, or the callback also processes confirmations started by unrelated forms. `sendDoubleOptinEmail() === false` means "not sent now" (wrong status, resend window, or invalid DOI configuration), not a failed contact write; a `true` return means the send path ran, not that delivery or human intent was proven. The skill closes on the honest limit: a clicked link demonstrates link access, and automated mail scanners follow GET links — DOI is not strong identity verification for high-risk account actions. A ten-point audit checklist and `references/implementation-contract.md` carry the endpoint contract and status handling; ships an `agents/openai.yaml`.

### Changed — five skills re-grounded on FluentCRM 3.1.13

`fluentcrm-contact-models`, `fluentcrm-companies-model`, `fluentcrm-event-tracking`, `fluentcrm-automation-sequence-models` and `fluentcrm-smartcodes-segments` were re-verified against **core 3.1.13 + Pro 3.1.13** on **WordPress 7.1** (core 3.1.13 declares `FLUENTCRM_MIN_PRO_VERSION` as 3.1.13). No behavioral corrections were needed — the documented APIs, hook names, transformer list, funnel batch filters and pivot semantics all still hold — so the changes are the version metadata, the in-prose version references, and `wp-skills-plugin-version-tested` normalized to a bare `3.1.13` (which also clears the validator's version-format warning on these five). Verified source paths now start at the documented plugin root, and two descriptions stopped embedding `->` arrow syntax.

`fluentcrm-contact-models` additionally gained a **double opt-in boundary** section — the two-step flow and the rule against `$forceUpdate = true` from a public form, pointing at the new skill for the full matrix — plus an explicit warning that public request values must not be passed to the list/tag attach helpers, and a cross-reference row for public subscription orchestration.

Domain README gained the new skill row and an intro line for public signup forms; root README domain row and skill counter 255 → 256; `skills-index.json` regenerated.

## 2026-08-22 (elementor: classic `Widget_Base` widget development, 2 new skills)

The domain covered Dynamic Tags, large-dataset pickers, markup experiments and deprecations, but had **no skill for building an actual widget** — the most common reason someone writes an Elementor addon. Two skills close that gap, grounded against **Elementor Free 4.2.3 / Pro 4.2.2** on WordPress 7.1 with verified source paths (`includes/base/widget-base.php`, `controls-stack.php`, `element-base.php`, `includes/managers/widgets.php`, `controls.php`, `elements.php`, `includes/controls/`, `includes/elements/repeater.php`, `assets/js/frontend.js`, plus `includes/widgets/heading.php` and `icon-list.php` as native models).

Both use **V3 to name the classic editor/widget architecture, not an installed 3.x version** — the `Widget_Base` / `Controls_Stack` model is still available and still what core widgets use on 4.2.3. Atomic Widgets / Editor V4 is deliberately out of scope while its prop, control and style contracts keep moving, and the skills state the boundary rather than implying it: an identity test table maps `Widget_Base` / `Controls_Manager` / `register_controls()` to in-scope and `Modules\AtomicWidgets` / `Atomic_Widget_Base` / prop types to out-of-scope, the two models may coexist only behind separate classes and registration paths, and a V3 control array must never be translated into an Atomic schema by guesswork. The Atomic boundary itself was verified in `modules/atomic-widgets/`.

### Added — `elementor/elementor-v3-widget-development`

The addon-lifecycle half: fail-safe companion bootstrap (`Requires Plugins`, `did_action( 'elementor/loaded' )`, `ELEMENTOR_VERSION` and PHP gates, and the rule that a `Widget_Base` subclass file must not be included before Elementor exists or a missing plugin fatals before the notice can run), registration through `elementor/widgets/register` with `$widgets_manager->register( new Widget() )` (`widgets_registered` deprecated since 3.5.0), and **`get_name()` as persisted identity** — it becomes `widgetType` in saved Elementor JSON, drives CSS classes and the frontend-ready hook, so renaming it breaks existing content and a collision silently replaces another plugin's registered object.

Rendering is framed as PHP-canonical: `get_settings_for_display()` versus raw `get_settings()`, re-validating enumerations at output time because saved JSON / imports / filters / dynamic tags bypass the editor's option list, escaping at the final context, `add_render_attribute()` / `print_render_attribute_string()` / `add_link_attributes()`, `add_inline_editing_attributes()` and `get_repeater_setting_key()`. `content_template()` is optional Backbone parity — never the place for authorization or sensitive lookups — and `render_plain_content()` gets its own decision (search/SEO/feeds, or an empty string for functionality that must not survive deactivation). Assets register once on a WP enqueue hook and reach the page through `get_style_depends()` / `get_script_depends()`; frontend JS initializes from `frontend/element_ready/{name}.default` idempotently and `$scope`-bound, because editor rerenders fire it repeatedly and DOM-ready alone misses them. Output caching gets the strictest rule: `is_dynamic_content()` defaults to `true`, and returning `false` requires proving cross-user, cross-request output stability — Elementor detecting configured dynamic tags does not prove arbitrary PHP is static. `references/widget-contract-and-example.md` carries the full bootstrap, a complete widget, the frontend handler pattern and a five-part release test matrix.

### Added — `elementor/elementor-v3-widget-controls`

The editor-contract half, built on **built-in controls only** (custom control classes stay out — a separate lifecycle, asset and compatibility problem). Starts from output and data shape rather than panel appearance, because `URL`, `MEDIA`, `ICONS`, `SLIDER`, `DIMENSIONS`, `GALLERY` and `REPEATER` each return a structured array, not a string — a value-shape table pairs every control with what `render()` actually receives, and dedicated renderers (`Icons_Manager`, attachment APIs, link attributes) handle the ones that need them.

The load-bearing rule is that **control definitions are not a security boundary**: a `SELECT` option list does not constrain an imported, filtered or database-set value, a UI range does not prove the saved number is in range, a dynamic tag can replace the value at display time, and a condition-hidden control still exists in raw document data while its display value may be `null`. Conditions are panel UX, not authorization; `frontend_available` is exposure, not secure transport. Also covers wrapper-scoped `selectors` with `{{VALUE}}` / `{{SIZE}}` / `{{UNIT}}` / `{{CURRENT_ITEM}}`, `selectors_dictionary` and allowlisted `prefix_class` instead of interpolating editor text into declarations, simple `condition` versus compound `conditions` (and Elementor's documented non-support for an inner repeater field depending on an outer control), group controls without recreating their internal IDs, and repeaters keyed by `_id` rather than array order with bounded per-row work. Includes a genuine 4.x testing trap: with control optimization active, style controls live in a separate `style_controls` stack that `get_controls()` merges only when `Performance::is_use_style_controls()` holds for the context — so assert registration with `get_controls( 'known-id' )`, never by inventorying `array_keys( get_controls() )` from a frontend/CLI context. Catalog, value shapes, selector tokens, group controls, the repeater pattern and an output-policy matrix live in `references/built-in-controls-and-patterns.md`.

Both skills ship an `agents/openai.yaml` and cross-link each other plus `elementor-experiments-and-markup` (icon rendering and the wrapper markup that optimized-markup mode removes) and `elementor-dynamic-tag-ajax-select` (large datasets, Pro-detect with a free-safe manual-ID fallback). The domain README intro was rewritten to lead with widget development and to state the V3-naming and Atomic-exclusion decision up front; root README domain row updated, skill counter 253 → 255, `skills-index.json` regenerated.

## 2026-08-22 (wordpress: post-password content gating)

### Added — `wordpress/wp-password-protected-content`

WordPress's built-in shared-password gate, grounded against **WordPress 7.1** source (`wp-includes/post-template.php`, `wp-login.php`, `class-wp.php`, `class-wp-query.php`, `comment.php`, the posts/comments REST controllers, and the post-meta / post-data block bindings). The skill exists because `post_password` is routinely mistaken for authentication: the value is stored **plaintext** in `wp_posts.post_password`, the body is not encrypted, and the browser cookie is a **site-scoped** proof — it is not keyed by post ID, so posts sharing a password unlock together and only one distinct password works per browser at a time. There is no per-reader identity, revocation list, attempt counter, or audit trail, and logged-in users do not bypass the frontend check. A decision table sends per-user grants, hidden post existence, private files, and high-value data to authenticated authorization instead.

The load-bearing rule is that **core protects the ordinary content/excerpt path, not your data access**. A built-in output matrix records what 7.1 actually covers (singular content/excerpt, post classes, core post-data/post-meta bindings, comments, feeds/enclosures, logged-out `WP_Query` search, the core posts REST response) against what does not — `get_post()`, `get_post_field()`, raw `$post->post_content`, `get_post_meta()` and custom tables, `$wpdb`, applying `the_content` to a raw string, featured images and public uploads URLs, custom REST/GraphQL routes, and search indexers. Same for listings: `has_password` / `post_password` are `WP_Query` **selection** filters, not access checks, and the anonymous search exclusion does not extend to archives, custom SQL, REST collections, third-party indexes, or logged-in users.

Extension guidance is contract-preserving rather than rip-and-replace: patch `the_password_form` with `WP_HTML_Tag_Processor` so the action, field names, `redirect_to`, unique label/input IDs, error announcement and translations survive — a full-form rewrite also silently drops 7.1's `.wp-block-button` / `.wp-block-button__link` wrapper and its enqueued block style. Bypasses are framed as authorization policy (`current_user_can( 'edit_post', … )` is defensible for editorial preview; `read_post` is not a membership check, and the filter reaches comments, blocks, feeds and REST preparation alike). REST/headless covers the single-item `password` parameter, empty `content.rendered` with `protected: true`, `rest_post_incorrect_password` / 403, `context=edit`, and the fact that a password in a query string lands in browser history, proxy/CDN logs, analytics and traces. Caching gets its own contract — core's no-cache headers only help once the request reaches WordPress, so an edge cache must bypass protected URLs and `wp-postpass_` cookies, and purging never fixes a design that mixes locked and unlocked variants.

Ships a HIGH/MEDIUM/LOW/INFO severity guide with one deliberate false-positive guard: the core form's missing nonce is **not** CSRF on its own, since the handler only changes the visitor's own post-password cookie. Also scoped out explicitly — login/reset/Application Passwords, membership and paywall systems, whole-site protection, and legacy code that merely reuses the `post_password` column for internal values (Action Scheduler claim IDs, old WooCommerce order keys). Contracts for the runtime sequence, the six extension hooks (`post_password_required`, `the_password_form`, `the_password_form_incorrect_password`, `post_password_expires`, `protected_title_format`, `login_form_postpass`), REST behavior, queries and caching live in `references/runtime-and-extension-contracts.md`; the skill ships an `agents/openai.yaml`. Domain README row, skill counter (252 → 253), and `skills-index.json` updated.

## 2026-08-20 (repo: skill-submission form retired)

The **Submit a skill** issue form and the bot behind it are gone. Nobody ever submitted through it, and the grounding requirement this collection runs on — every skill verified against a real installation of the plugin it describes — can't be satisfied by a PR generated from a form, so new skills are written by the maintainer. Removed `.github/ISSUE_TEMPLATE/new-skill.yml`, `.github/workflows/issue-to-pr.yml` and `.github/scripts/build-skill-pr.js`; `validate-skill.yml` and `build-skills-index.yml` dropped their now-unreachable `submission/**` triggers, and the Dependabot note no longer claims a SHA-pinned third-party action — the only one lived in the deleted workflow. **Report a skill problem**, **Request a skill** and **Question** are unchanged and now cross-link to *Request a skill* where they used to point at the submission form; `CONTRIBUTING.md` and the PR template say the same. Direct PRs against `contrib` remain the route for editing skills that already exist.

`validate-skill.js` also gained `scripts/` to its path-scope exemptions, next to `.github/`, `schemas/` and `rules/`. `scripts/sync-skills.sh` landed on `main` in July via a direct push, which skips the validate workflow — the first PR that carried the file (the contrib sync) failed on "changes outside permitted paths". Same silent-failure class as the earlier missing-domain and CHANGELOG.md scope gaps.

Also folded in the one-line `better-data/README.md` correction that had been sitting unmerged on the `Lonsdale201-patch-1` branch — the library needs **WordPress + PHP 8.3+**, not "WordPress 8.3" — and deleted that branch. No skill content changed; counters unchanged.

## 2026-08-20 (wordpress + plugin-scaffold + theme-development + dev-tooling: WordPress 7.1 re-grounding, 15 new skills)

The four WordPress-core domains move from **7.0.1** to **WordPress 7.1**, sourced from the [7.1 Field Guide](https://make.wordpress.org/core/2026/08/05/wordpress-7-1-field-guide/) and its dev notes. **15 new skills** cover the 7.1 surface the collection had no skill for at all — the editor/block layer (Interactivity API, Block Bindings, block registration and assets, the always-iframed editor, editor components, DataViews/DataForms), the new public core APIs (View Config, JSON Schema preparation, SVG Icons, Style Engine), client-side media processing, speculative loading, comment Notes, the admin toolbar, and a first block-theme skill (`theme.json` / Global Styles). **66 existing skills** were re-grounded, 36 of them with real content changes rather than a version bump. Every touched skill records `wp-skills-wp-version-tested: "7.1"`, and 26 skills across these four domains now ship an `agents/openai.yaml`.

Three themes run through the batch. First, **7.1 moves several editor assumptions**: the post editor is always iframed, so `document` / `window` in editor JavaScript no longer means the canvas; `@wordpress/components` removed Navigation and `__experimentalApplyValueToSides` and defaults form controls to 40px; and `WP_List_Table` renders the primary column as `<th scope="row">`, which breaks CSS/JS that assumed every body cell is a `td`. Second, **exposure is not authorization** — the Abilities API's new `meta.public` seeds `show_in_rest` but grants nothing, the SVG Icons and View Config REST routes are authenticated rather than public, and `wp_prepare_json_schema_for_client()` publishes a schema without adding server-side validation for the keywords it allows. Third, **a toolchain that passes is not a 7.1 audit**: WPCS 3.4.x knows symbols through 7.0 and the newest tagged `wordpress-stubs` is 7.0.1, so a green lint / PHPStan run cannot prove 7.1 compatibility.

### Added — `wordpress/wp-interactivity-api`

Server-directed interactive blocks: `block.json` `interactivity` support and `viewScriptModule`, the PHP state/config/context helpers, the `data-wp-*` directive rules, `@wordpress/interactivity` stores, hydration, async actions, and the 7.1 binding rules to audit. Covers server/client mismatch debugging and client-side-navigation compatibility, with the directive table, store contract and hydration-mismatch playbook in `references/contracts-and-debugging.md`.

### Added — `wordpress/wp-block-bindings-api`

Binding block attributes to post meta, post/term data, pattern overrides, custom tables, or remote data. Separates **PHP source registration from editor registration** (two different concerns, commonly conflated), and covers `metadata.bindings` markup, the supported-attribute filters, context, editing callbacks, permissions, caching, and 7.1's `core/list-item` addition. `references/editor-and-security.md` holds the editor half plus the permission and caching detail.

### Added — `wordpress/wp-block-registration-and-assets`

Block metadata and assets through the public APIs: `register_block_type` / `register_block_type_from_metadata`, API version 3, metadata collections, PHP-only `autoRegister` blocks on 7.0+, dynamic rendering and wrapper attributes, editor/frontend asset fields versus script modules, deprecations, transforms, and variations. The 7.1 support changes (`background.gradient`, `dimensions.minWidth`, Custom HTML `innerContent`, List Item bindings) and the always-iframed asset consequences are tabulated in `references/wp-71-block-contracts.md`.

### Added — `wordpress/wp-block-editor-iframe-compatibility`

The migration skill for the always-iframed post editor. The load-bearing rule is that **global `document` is the parent UI, not the canvas**: use `ownerDocument` / `defaultView` and `useRefEffect` from `@wordpress/compose`, put block styles in the block's own metadata so they reach the iframe document, and prefer editor APIs over DOM scraping for selection and measurement. Also covers portals/popovers, the persistent admin toolbar's effect on measurements, Document-Isolation-Policy interaction with media, classic-theme behavior, and a migration audit plus test matrix.

### Added — `wordpress/wp-editor-components`

Public `@wordpress/components` usage and the 7.1 migration: correct dependency handles, accessible controlled controls, the **40px form-control default** that shifts existing layouts, the removed Navigation and `__experimentalApplyValueToSides` APIs, the Navigator migration, the Emotion-to-SCSS styling change, and `View`'s now-no-op `css` prop. `references/wp-71-migration-matrix.md` carries the per-component removal/replacement matrix.

### Added — `wordpress/wp-dataviews-dataform`

Admin data interfaces built on the public `@wordpress/dataviews` DataViews, DataViewsPicker and DataForm components — the WordPress build contract, controlled data flow, defining fields once, action/write contracts, server-driven REST queries with bounded pagination, and the rule that **DataForm is an edit buffer**, not a store. Includes the 7.1 component migration notes and an accessibility/selection test matrix; contracts and security detail in `references/contracts-and-security.md`.

### Added — `wordpress/wp-view-config-api`

7.1's entity list/form defaults for DataViews-based Site Editor screens. Built around **generating the dynamic hook instead of guessing it** (`wp_get_entity_view_config_hook_name( 'postType', 'book' )`, kind/name segments lowercased), the four top-level keys, `WP_View_Config_Data`'s merge/replace/set/remove semantics and which is least destructive, null/reset behavior, composing with other plugins' callbacks, and the authenticated `wp/v2/view-config` route with CPT/taxonomy capability mapping. Patch semantics in `references/patch-semantics.md`.

### Added — `wordpress/wp-json-schema-api`

`wp_prepare_json_schema_for_client()` and `wp_get_json_schema_allowed_keywords()`: draft-04 versus `rest-api` profiles, required-property conversion, recursive cleanup, empty-object defaults, and the `wp_json_schema_allowed_keywords` filter. The boundary is stated explicitly — **preparation is publication, not enforcement**: allowing a keyword does not make the server validate it, and schema publication, REST validation, sanitization and application authorization stay four separate jobs. Profiles and normalization detail in `references/profiles-and-normalization.md`.

### Added — `wordpress/wp-svg-icon-api`

The 7.1 Icons API: `wp_register_icon_collection` / `wp_register_icon` / `wp_get_icon`, collection-before-icon ordering, `content` versus `file_path` (with lazy file reads), core's SVG sanitization limits and what they do **not** cover, accessible label versus decorative rendering, deliberate unregistration, duplicate handling, and the fact that the REST icon/collection routes are **authenticated, not public-anonymous**. API contract in `references/api-contract.md`.

### Added — `wordpress/wp-style-engine`

The public Style Engine surface — `wp_style_engine_get_styles`, `wp_style_engine_get_stylesheet_from_css_rules`, `wp_style_engine_get_stylesheet_from_context`, style objects, preset tokens, selectors, rule groups, and 7.1's declaration options including `!important` support. Two rules carry the skill: **contexts are request-local aggregation, not persistence**, and selector / at-rule input is a security boundary, not a passthrough. Output and testing detail in `references/output-and-testing.md`.

### Added — `wordpress/wp-client-side-media-processing`

7.1's browser-side media pipeline. The core requirement is to **model both processing paths** — `wp_is_client_side_media_processing_enabled()` can be on or off for the same site — and to keep upload integrations path-independent: the REST create/sideload/finalize workflow can call `wp_generate_attachment_metadata` more than once, and server-only image hooks must not be assumed to run. Also covers `generate_sub_sizes` / `convert_format`, byte and dimension limits, Document-Isolation-Policy, `crossorigin` and WASM/CSP requirements, external-image sideloading, and fallback behavior.

### Added — `wordpress/wp-speculative-loading`

Speculation Rules configuration and audit: prefetch versus prerender, eagerness, safe URL exclusions, custom rules, per-link opt-out, and 7.1's host default constants. The safety model is the point — **speculative GETs must be side-effect-free**, so plugin-owned carts, logout and other destructive links, and personalized or session-dependent pages need explicit exclusion. Rule shapes and the verification matrix in `references/rules-and-test-matrix.md`.

### Added — `wordpress/wp-comments-notes-api`

Comments and editor Notes as **two different things sharing one table** — public comments versus Notes, enabling Notes for a custom post type, capability-aware queries and mutations, REST note permissions, note status and mentions, inline markers, and the 7.1 changes to the notification filter and ping behavior. Query arguments, notification filters and ping semantics in `references/queries-notifications-pings.md`.

### Added — `wordpress/wp-admin-toolbar`

`admin_bar_menu` and the `WP_Admin_Bar` node contract: capability-aware links, parent/child ordering, accessible markup, and the frontend/admin/network/editor contexts — including 7.1's **persistent toolbar in the Post and Site Editors**, which is where most existing toolbar code needs a fix or a hide. Covers performance/state discipline (no per-request query in a node callback) and a context test matrix; node contract in `references/node-contract.md`.

### Added — `theme-development/block-theme-global-styles`

The domain's first block-theme skill: `theme.json` schema version 3, responsive mobile/tablet viewport states, block and element pseudo-states, Navigation Link current-state styles, style variations, CSS generation, 7.1's background gradients / minimum width / text shadow / block visibility controls, sanitization, merge order and the cascade, and editor / front-end parity. Frames responsive design **as states rather than ad-hoc media queries**, and insists on validating behavior, not just JSON syntax. `references/theme-json-71.md` holds the 7.1 schema delta.

### Updated — `wordpress/wp-presence-api` (v0.1.4 awareness note to v0.1.23 integration skill)

The largest single change in the batch. The skill was deliberately awareness-only ("do not invent function signatures"); Presence API 0.1.23 is documented enough to integrate against, so it is now a real integration skill: the seven public PHP functions, post and admin rooms, the per-site `wp_presence` table and TTL, Heartbeat transport, the REST read/write/delete/rooms endpoints, per-room capabilities and ownership, pagination and payload limits, post-type opt-in, the `usePresenceUsers` source hook, stale-screen revisions, collaboration hooks, and cleanup / multisite provisioning. It still states plainly that this is an **experimental feature plugin, not WordPress 7.1 core** — pin it and feature-detect, because the `0.1.x` contract can still change. `wp-skills-plugin` moves from `wordpress` to `presence-api`, so it is the batch's only new product.

### Updated — `wordpress/wp-abilities-api`

7.1 adds unified public exposure metadata, filtered discovery, a complete execution-filter lifecycle, client-safe schema preparation, REST collection filters/pagination, and schema-aware run-input coercion. The exposure section was rewritten around the new precedence: **`meta.public` seeds `show_in_rest`, an explicit `show_in_rest => false` overrides it, and neither flag grants execution permission**. `wp_get_abilities()` now takes an `$args` array; schemas going to non-WordPress clients go through `wp_prepare_json_schema_for_client()`; and the MCP-adapter claim was corrected — exposure is adapter configuration and metadata dependent, so a registered or merely `public` Ability does not automatically become an MCP tool. The 7.1 route, lifecycle and filtering detail moved to `reference.md`.

### Updated — `wordpress/wp-connectors-api`

7.1 adds `application_password` alongside `api_key` and `none`. Documents the credential-source precedence (environment, constant, database), the single `username:password` environment / constant string split on the **first** colon so passwords may contain colons, the generated `connectors_{$type}_{$id}_{$method}` setting name, and the boundary that this is for an *external* WordPress-style Basic pair — not for an API key and not for the current site's Application Passwords UI. Adds a feature-detection note for sites still on 7.0.

### Updated — `wordpress/wp-admin-list-table`

7.1 renders the primary column as `<th scope="row">` and the checkbox column as `<td>`, and adds `get_primary_column_aria_label( $item )` (the base implementation returns an empty string, so the `aria-label` is omitted unless a subclass opts in). The skill now covers overriding it with a short plain identifier, the rule that a subclass overriding `single_row_columns()` or a `_column_<slug>()` renderer must emit the same semantics itself, and the migration consequence: **CSS/JS selectors that required `td.column-primary` must target column classes instead of element names**.

### Updated — `dev-tooling/wp-phpunit-test-setup`

Two previously stated facts were wrong and are corrected. The installer does **not** avoid Subversion — it pulls release core as a WordPress.org tarball but uses `svn export` for the matching `wordpress-develop` test `includes/` and `data/`, so SVN, `tar` and MySQL client tools all have to be present. And there is **no universal per-test transaction rollback** for plugin code: core test cases and factories clean up after themselves, but custom tables, raw SQL and external side effects do not, so "the suite rolls back" is not a cleanup strategy. The PHPUnit-9.x ceiling is re-verified for 7.1 (PHPUnit 9 on PHP 7.4 through 8.5, core's `phpunit.xml.dist` on the 9.2 schema), and generated CI is reframed as a starting point to inspect rather than trust.

### Updated — `dev-tooling/wp-phpcs-coding-standards`

WPCS moves to **3.4.1, which is a security release**: it fixes arbitrary command execution in `WordPress.WP.EnqueuedResourceParameters` when scanning untrusted PHP, affecting the `WordPress` and `WordPress-Extra` rulesets — so developer machines and CI runners need the update, not just production dependencies. Pins are now `wpcs ^3.4.1` with `phpcs ^3.13.5`. Adds the 7.1 caveat: WPCS 3.4.x knows core symbols and deprecations through 7.0, so a missing 7.1 rule is not evidence of compatibility.

### Updated — `dev-tooling/wp-phpstan-static-analysis`

Corrects a claim about the extension: the narrow `apply_filters()` extra-argument `ignoreErrors` regex comes from `phpstan-wordpress`'s **documented example**, not from the installed `extension.neon` — so it has to be added deliberately, and not generalized to unrelated calls. Adds the stub-freshness rule: the newest tagged `php-stubs/wordpress-stubs` is 7.0.1, so 7.1-only symbols may report as unknown; feature-detect and add a small reviewed project stub rather than suppressing broadly, and treat a green run as incomplete for a 7.1 API audit.

### Updated — `plugin-scaffold/wp-plugin-bootstrap`

Adds 7.1's `get_file_data()` change (a header line prefixed by either `<?php` or the short open tag is now recognized) with the explicit warning that this is **parsing compatibility, not a new recommended style** — it does not justify short open tags or expressions in metadata. The header matrix, verified load order, common-mistakes examples and i18n detail moved into `references/bootstrap-contracts-and-mistakes.md`, keeping SKILL.md under the spec's length recommendation.

### Updated — `plugin-scaffold/wp-plugin-lifecycle`, `wp-plugin-rewrite-rules`, `wp-plugin-architecture`, `wordpress/wp-filesystem-api`

Progressive-disclosure restructures: the long code walkthroughs moved into a new `references/` companion each (`uninstall-and-multisite.md`, `custom-rules-and-endpoints.md`, `layout-and-review-examples.md`, `patterns-and-mistakes.md`) with net more material than before, not less. The uninstall reference also tightens its own example — dynamic transient cleanup now escapes `LIKE` wildcards with `$wpdb->esc_like()` and goes through `$wpdb->prepare()` instead of interpolating a prefix into query text.

### Updated — `wordpress/wp-admin-drag-and-drop`

7.1 ships jQuery UI **1.14.2** (was 1.13.3) and sets `jQuery.uiBackCompat = true` before `jquery-ui-core`. The documented widget APIs are unchanged, but the skill now says what the flag does not promise: code reaching into underscored widget methods, copied internals, generated class details, or deprecated `$.ui.plugin` behavior needs regression testing. The `jquery-touch-punch` note is reframed as compatibility support rather than a modern pointer-events accessibility layer.

### Updated — 7.1 re-grounding across the remaining core skills

Additive 7.1 passes, each stating the new behavior and what it does not change: `wordpress/wp-admin-notices` (the 7.1 `wp_dashboard_quick_press( $message, $notice_type )` second argument), `wp-admin-media-frame`, `wp-api-fetch-client`, `wp-rest-api`, `wp-html-api`, `wp-utf8-text`, `wp-ai-client`, `wp-http-api-client`, `wp-security-audit`, `wp-file-upload-security`, `wp-privacy-personal-data`, `wp-accessibility-audit` (plus `references/tooltips-71.md`), `wp-admin-form-controls`, `wp-admin-settings-api`, `wp-admin-postbox-sortable`, `dev-tooling/wp-phpunit-writing-tests`, `plugin-scaffold/wp-plugin-assets-loading`, `wp-plugin-cron`, and the classic-theme skills `classic-template-hierarchy`, `classic-theme-structure`, `classic-theme-assets-build`, `classic-theme-media-images` and `classic-theme-comments-discussion`. A further 30 skills received version metadata only.

### Housekeeping

Four corrections were applied on top of the incoming batch, where it had drifted from the repo:

- **The 2026-08-14 i18n finding was restored.** The batch predated commit `ebe4a60` and replaced the verified version boundary with "on WordPress 6.5+ ... normally auto-discovered", which is wrong. `plugin-scaffold/wp-plugin-bootstrap` (SKILL.md and its new reference) and `wordpress/wp-i18n-audit` again state that a **bundled** translation is registered from the plugin header only on **WP 6.8 and up** — from `Domain Path`, or the plugin root when that header is absent — and that on 6.7 and earlier nothing looks inside the plugin folder. `Domain Path` is back to load-bearing rather than an optional LOW finding: a bundled translation with neither `Domain Path` nor `load_plugin_textdomain()` is a MEDIUM.
- **`dev-tooling/README.md`** dropped `wp-strauss-namespace-prefixing`, `wp-env-local-dev` and `wp-docker-compose-stack` (the batch's source predated them). All three rows and the intro mention are restored; the domain lists 7 skills again.
- **`## References` normalized in 8 new skills.** Two ended with `## Primary sources` and six had no sources section at all; all now use the collection's standard `## References`. All 252 skills use the same section name.
- **`plugin-scaffold/README.md`** regained the `references/native-wp-cron-patterns.md` pointer on the `wp-plugin-cron` row.

Root README counters bumped (skills 237 to 252, plugins 30 to 31 — `presence-api` is the one new product); the `wordpress/` and `theme-development/` domain rows describe the new 7.1 and block-theme coverage. Domain READMEs rewritten for `wordpress`, `theme-development`, `plugin-scaffold` and `dev-tooling`. `skills-index.json` regenerated. `node .github/scripts/validate-skill.js --all` passes; the only warning in these four domains is the pre-existing `wp-i18n-audit` length note.

## 2026-08-20 (woocommerce: WooCommerce Stripe Gateway 10.9.0 re-grounding)

Five `wc-stripe-*` skills re-verified against **WooCommerce Stripe Gateway 10.9.0** on WooCommerce 11.0.1, from local plugin source. No new skills; the changes are the kind an integration only finds after an upstream release moves a boundary.

`wc-stripe-add-payment-method` records that **`WC_Stripe_UPE_Payment_Gateway` is the `stripe` gateway** and `WC_Gateway_Stripe` is only a deprecated compatibility subclass, that Optimized Checkout is deliberately disabled on Add payment method, and — new in 10.9 — that Stripe.js is loaded from `https://js.stripe.com/dahlia/stripe.js` with API version `2026-03-25.dahlia` under the `stripe` handle. Treat that origin and version as a deployment invariant: do not deregister the handle or substitute an older Stripe.js, and test Add payment method, classic checkout, Blocks, Optimized Checkout and Express Checkout together whenever another extension touches it.

`wc-stripe-webhooks` documents that 10.9 updates the stored pending-webhook count **only after signature validation succeeds** (custom webhook code must not write health counters from an unverified payload), and adds the new connected-account binding: after signature validation the gateway compares a Connect event's `account`, or an agentic delegated-checkout event's `context`, against the cached connected account ID for the active mode. The skill is explicit that this check **fails open** when the event carries no account/context or the connected account is unknown — it is not a substitute for signature verification. Also covers 10.9 serializing deferred PaymentIntent and Checkout Session success against the return/3DS path with the order lock, re-queueing a collision rather than dropping it.

`wc-stripe-subscriptions` adds the internal shared hook manager that keeps the main gateway and the lazily created Optimized Checkout method from registering the same subscription callbacks twice (so do not instantiate Stripe gateway objects yourself), and the new public `wc_stripe_subscription_renewal_blocked_by_radar` observer that fires after a Radar-blocked renewal order has been handled — the 10.7+ behavior of cancelling the pending WCS retry is now paired with a supported extension point instead of a private path.

`wc-stripe-future-payments` and `wc-stripe-link-payments` cover Adaptive Pricing and Link. Adaptive Pricing runs through a Stripe Checkout Session rather than an ordinary PaymentIntent, and 10.9 exposes `wc_stripe_is_adaptive_pricing_supported( true, WC_Cart|null $cart )` as a **final opt-out after** Stripe's own account, settings, page, subscription, pre-order and deposit checks — the documented place to exclude an incompatible plan. Link gains its own `link_button_locations` and `link_button_size` settings instead of inheriting Apple Pay / Google Pay appearance (existing stores are migrated), its Express Checkout client now uses Woo Store API calls for shipping and variable-product cart mutations, and the local-token projection behavior on disable / re-enable now depends on Optimized Checkout state.

`wc-stripe-link-payments` also had its trailing `## Verified sources` heading normalized to the standard `## References` with a `- Verified source paths:` sub-list — the same drift the 2026-08-06 housekeeping entry fixed, reintroduced by this drop's source.

## 2026-08-17 (jet-engine: JetEngine 3.8.14 re-grounding, 2 new skills, 3 rewritten)

The whole `jet-engine/` domain moves from **3.8.8.2** to **JetEngine 3.8.14**, source-audited against the locally installed plugin and smoke-tested on **WordPress 7.0.4 / PHP 8.3.30** where module state allowed it (the inactive CCT and Data Stores modules were initialized only inside an isolated WP-CLI process, without changing saved module settings). **Two new skills** cover the two data-owning modules the domain never documented — Custom Content Types and Data Stores — and the **three existing skills were rewritten**, not just re-versioned: each one carried at least one claim that no longer holds on 3.8.14. All five now ship a `references/` companion and an `agents/openai.yaml`, and record `wp-skills-wp-version-tested: "7.0.4"`.

Two findings repeat across the batch, and both are the kind an extension only discovers in production. First, **a fired hook is not a committed write**: CCT's `created-item` / `updated-item` / `delete-item` actions all run *before* `Item_Handler` evaluates its insert-ID and `$wpdb` error branch, and Data Stores' `before-remove-from-store` fires *after* the value is already gone — so none of them can veto, and none of them prove the row changed. Second, **JetEngine's user-facing signals are not access control**: a Dynamic Visibility condition only decides whether markup is printed, Data Store membership and counters are written by unauthenticated `nopriv` AJAX with no nonce or ownership check, and CCT REST treats an empty capability (or the literal `public`) as "anyone" while never checking item ownership. Every skill in the batch states the boundary explicitly rather than leaving it implied.

### Added — `jet-engine/je-custom-content-types`

CCT rows are custom-table records, not posts, and the skill is built around the Factory / `Item_Handler` / DB triple rather than post APIs. Covers module timing (module construction on `jet-engine/init`, saved types registered on `init` priority 10, so resolve a factory later and fail closed), the service-column data model (`_ID`, `cct_status`, `cct_author_id`, `cct_created`, `cct_modified`, `cct_single_post_id`), canonical create/update through `update_item()` (same call for both — `_ID` decides) with the caveat that programmatic calls do not necessarily apply every configured UI default, and the per-slug lifecycle hooks including the trap that **`updated-item/{slug}` also fires after a create** with an empty previous-item array (use `created-item/{slug}` for creation-only behavior).

Three source-verified 3.8.14 behaviors that break integrations: **`raw_delete_item()` performs no access check at all** (it is the programmatic primitive; `delete_item()` is the capability-guarded admin path that can redirect or `wp_die()`), it permanently deletes the linked `cct_single_post_id` — and with `delete_item_on_single_delete` enabled the reverse also holds, so cleanup hooks must be designed for both directions and guarded against recursion; the low-level delete path **does not reset the DB object's in-request `_found_items` cache**, so a same-request `get_item($id)` can still return a deleted row; and the factory DB's **output-format flag is shared mutable request state** — CCT Query Builder sets it to `OBJECT` while `Item_Handler` assumes array rows, so normalize to `ARRAY_A` (and restore the previous flag in `finally`) before mutating in a request that already queried. Also documents the `jet-cct` REST surface and its two independent gaps: an empty or `public` capability makes that operation public, and capability checks are global — they never enforce item ownership. Ships `references/cct-query-rest-hooks.md` (exact hook signatures, the confusing `rest_put_enabled` = *create* / `rest_post_enabled` = *update* legacy naming, list parameters, `Jet-Query-Total` / `Jet-Query-Pages` headers, filter names, query-row shapes).

### Added — `jet-engine/je-data-stores`

Favorites, bookmarks, likes, comparisons, and recently-viewed items across all five backends, with the storage matrix (`cookies`, `session`, `user-meta`, `local-storage`, `user_ip`) stating for each one where state actually lives, whether PHP can read it, and what it does *not* prove about identity — `user_ip` is keyed by an MD5 of a header-derived IP and is collision- and shared-network-prone; `is_user` means the stored *IDs* are users, not that the store belongs to the current user.

The load-bearing sections are the ones about mutation. **`Factory` has no public high-level `add()` / `remove()` wrapper**, so calling `$store->get_type()->add_to_store()` / `->remove()` directly (as JetFormBuilder's own add action does) changes backend state while bypassing size enforcement, count maintenance, AJAX fragments, and the add/remove hooks — the skill's answer is one integration-owned service that validates actor and item, confirms a real membership transition before touching a counter, and emits its own idempotent domain event. Three 3.8.14 defects are called out with regression guidance: `before-remove-from-store` **fires after the store type already removed the value** (it cannot veto and cannot read pre-mutation state, despite the name); bounded `store_on_view` eviction **does not reconcile the evicted item's counter** through the normal decrement path; and for `local-storage` the PHP `get()` is empty, so the Factory `get_count()` / `in_store()` wrappers can reach `count(null)` / `in_array(..., null)` on PHP 8 — branch on `is_front_store()` and never read a missing server result as an empty browser store. Plus the anonymous trust boundary (every server-side store registers `nopriv` add/remove; `post_id` and slug are validated, nothing else — and a nonce would fix CSRF, not make a public signal trustworthy), the `manage_options` + nonce admin clear path, `data-stores-query` and the CCT bridge (`is_cct` / `related_cct`, stored-order preservation, the generated `{store_slug}_count` service column, mutually exclusive with `is_user`), and custom store types via `jet-engine/data-stores/register-store-types` — where the manager **reuses one store-type object for every configured store** and calls `on_init()` from each Factory, so initialization must be idempotent and per-store state keyed by slug. Ships `references/storage-mutation-query.md` (Factory surface, exact add/remove AJAX sequences, the 14 hooks, custom-type contract, counter meta keys, security review list).

### Updated — `jet-engine/je-query-builder-custom-type`

**The abstract-method list was wrong and would fatal on 3.8.14.** The skill documented five required `Base_Query` methods; there are **six** — `set_filtered_prop($prop = '', $value = null)` is also abstract, and omitting it leaves the subclass abstract so JetEngine fatals the moment it instantiates the type. The MCP claim was also inverted: custom queries do **not** "automatically participate" in MCP exposure. In 3.8.14 the add-query tool lists the registered slug while persisting an **empty `converted_args`**, so the saved type-specific settings come back empty unless the type provides `mcp_description()` *and* returns a converter through `jet-engine/query-builder/mcp/get-converter/{slug}` — and that feature creates saved queries, it does not turn each saved query into an independently callable MCP tool.

Beyond the corrections: `set_filtered_prop()` is reframed as a **security boundary** (replace / merge / intersect / reject policy per property, with an explicit no-results sentinel when an intersection empties, because blindly replacing a tenant, owner, status, or visibility restriction leaks data); `setup_query()` is documented as the only way to read final arguments (dynamic + macro + `_id`-addressed nested-group merging, `get_args_to_explode()`, `_query_type`, `queried_object_id`) with the warning not to call `merge_dynamic_nested_args()` on the whole final query — it takes a *single* nested group with an `args` member; and the cache section separates `get_items()`'s automatic item caching (do not duplicate it in `_get_items()`) from count caching, which needs its own key and a `false !== $cached` test because `0` and `array()` are valid cached values. Also notes that JetEngine enqueues editor component files with an **empty dependency array**. Ships `references/runtime-editor-mcp.md` (editor contract, the `jet-query-component-{type}` localization name, stable `_id` requirements, filter-merge policies, REST endpoint audit list, converter wiring, `get_query_hash_args()` personalization, regression checklist).

### Updated — `jet-engine/je-listings-callback`

Two runtime contracts the old skill did not cover. **Literal zero does not survive the modern registration path**: 3.8.14 extracts arguments with `! empty($settings[$key])`, so a saved `0`, `'0'`, `false`, or `''` silently falls back to the declared default — and the default is read with `! empty()` too, so a declared default of `0` degrades to an empty string. If zero is a valid control value, pick a non-ambiguous UI representation and normalize in the callback, or use the legacy `jet-engine/listing/dynamic-field/callback-args` filter with `array_key_exists()`. **Output is not escaped for you**: `jet-engine/listings/dynamic-field/kses-output` defaults to `false` at the final render point, so the callback owns its escaping decision (`esc_html()` for text it renders, attribute-context escaping for URLs, `wp_kses_post()` or an opt-in KSES filter for intentional HTML — and never a pass-through for user-controlled shortcodes or callable names).

Also new: the return-type contract (raw arrays and objects are **not** silently stringified — they produce a visible JetEngine error listing available child keys), the sequential `filter_callbacks` chain where each formatter must accept the previous one's output rather than the original database shape, and `jet-engine/listings/non-scalar-callbacks` as the only sanctioned way to receive safely decoded array-backed values — added per callback, never as a workaround for malformed scalar data, and never replaced by a raw `unserialize()`. The original `is_callable()` gate finding (a bare static method name fails silently and the field renders empty) is preserved and moved into `references/callback-contracts.md` together with the full legacy three-filter recipe, chain test cases, and a render-cost checklist.

### Updated — `jet-engine/je-dynamic-visibility-condition`

Rewritten around the show/hide contract as a single rule — implement the **positive predicate**, return it for `show` and its inverse for `hide`, and never invert again for AND/OR because the checker combines the returned values — with the four-case polarity matrix as the required regression test. Registration guidance now insists the condition class be loaded *from* the `conditions/register` callback (or a guarded autoloader) so `Conditions\Base` exists when PHP parses the subclass. Adds the 3.8.14 behavior that **`jet-engine/modules/dynamic-visibility/condition/prevent-check` is used by JetEngine's own silent listing-asset preload** — bypassing that filter makes conditions run during a pass that is not rendering anything. Documents `get_current_value()`'s full resolution order (`WP_Post` / exact `WC_Product` post meta, `WP_User`, `WP_Term`, `WP_Comment`, listing-data property, current-post fallback, macro output), `adjust_values_type()` comparison modes, and that custom-control values arrive **only** under `$args['condition_settings']` — they are never copied to top-level `$args`. Keeps the standing warning that visibility is not authorization, and adds the render-cost rule (no per-card query in a Listing Grid) and the state-restoration rule (`finally`, never leave the listing object, query globals, locale, or current user changed). Ships `references/implementation-reference.md` (base contract defaults, the full checker `$args` shape, comparison pattern, custom groups, an eight-dimension regression matrix).

### Housekeeping

`jet-engine/README.md` intro and table rewritten around the five-skill domain and its 3.8.14 audit scope; the root README's jet-engine row extended with the CCT and Data Stores areas and the counters bumped (skills 235 → 237, plugins unchanged at 30 — all five skills use the existing `jet-engine` product). The two SKILL.md length exceptions recorded on 2026-07-13 are now resolved: `je-dynamic-visibility-condition` (533 lines) and `je-query-builder-custom-type` (731 lines) are 190 and 213 lines with their long material in `references/`, so no jet-engine skill exceeds the spec's 500-line recommendation and the domain is warning-free under `node .github/scripts/validate-skill.js --all`. `skills-index.json` regenerated.

## 2026-08-06 (housekeeping: `## References` section unified)

Six `woocommerce` skills ended their body with a `## Verified sources` heading and a flat path list instead of the collection's standard Agent-Skills `## References` section with a `- Verified source paths:` sub-list — a leftover from the 2026-07-13 format migration that later batches kept reproducing. Normalized in `wc-coupon-dynamic`, `wc-coupon-types-rules`, `wc-downloadable-products`, `wc-stripe-link-payments`, `wcs-cart-checkout-coupons`, and `wcs-subscription-downloads`. Heading and list structure only — no path was added, removed, or re-verified, and no guidance changed. All 235 skills now use the same section name.

## 2026-08-06 (woocommerce + learndash: WCS 9.1 and LearnDash 5.1.9 re-grounding, 2 new skills)

**Two new skills** plus **12 updated skills** re-verified against **WooCommerce Subscriptions 9.1.0** (on WooCommerce 11.0.0) and **LearnDash LMS 5.1.9** local source. All touched `wp-skills-plugin-version-tested` / `wp-skills-woocommerce-version-tested` values moved to the installed release, `wp-skills-last-updated` to `2026-08-06`.

Two themes run through the batch. On the WCS side, 9.1 tightens **authorization and shape boundaries** that extensions used to treat as loose: paying an existing switch order now needs a full guard set (not just a valid order key), relationship REST routes filter per object, and `payment_details` writes only land in gateway-declared slots. On the LearnDash side, the recurring point is that **access is not progress** — the new progress skill separates the completion/activity lifecycle from the enrollment skills, and 5.1.8+ changes the managed-group branch from *replace* to *union*.

### Added — `woocommerce/wcs-cart-checkout-coupons`

The missing WCS cart/checkout/coupon layer. Covers the **two-level cart model** (master `WC_Cart` = due today; the cloned, calculated `WC()->cart->recurring_carts` projections, `WC_Subscriptions_Cart::get_calculation_type()`, and why recurring carts must never be persisted or mutated as records), the four merchant-facing coupon types (`recurring_fee`, `recurring_percent`, `sign_up_fee`, `sign_up_fee_percent`) versus WCS's **internal transport types** (`renewal_fee`, `renewal_percent`, `renewal_cart`, `initial_cart` — never merchant-authored, never a durable identifier), eligibility extension without blanket-`true` on `woocommerce_coupon_is_valid` (and what `woocommerce_subscriptions_validate_coupon_type` actually switches off), **limited recurring coupons as payment limits** (`_wcs_number_payments` counted from paid, non-fully-refunded related orders with a non-zero matching discount — so never increment a custom counter at checkout), renewal-cart reconstruction and its pseudo coupon (9.1 compares coupon-line totals at Woo precision with a one-minor-unit tolerance — raw float equality misclassifies tax-inclusive recurring percentages as manual discounts), classic vs Cart/Checkout-block rendering with the Store API `extensions.subscriptions` / `subscriptions_cart_meta.hidden_coupon_codes` projections, and the **9.1 due-today subtotal contract**: WCS builds item subtotals on `woocommerce_cart_item_subtotal` at priority `1`, no longer filters `woocommerce_cart_product_subtotal`, and deprecates `get_formatted_product_subtotal()` / `get_due_today_subtotal()`. Ships `references/cart-checkout-contract.md` (calculation contexts, coupon-type matrix, hook signatures, renewal reconstruction, Store API shape, 9.1 regression assertions).

### Added — `learndash/learndash-course-progress`

Learner progress and completion as a **coordinated lifecycle** — progress usermeta, quiz attempts, activity tables, completion timestamps, parent steps, hooks, and group progress — instead of one usermeta write. Covers the operation-selection table, reading summaries/status without parsing display labels, single-step completion (`learndash_process_mark_complete`) versus bulk/administrative updates (`learndash_process_user_course_progress_update`, `learndash_user_course_complete_all_steps`), force and shared-step boundaries, the **5.1.8+ `learndash_user_progress_get_previous_incomplete_step()` contract**, safe mark-incomplete/reset paths (`learndash_delete_course_progress`, challenge-exam reset), completion and activity hooks, and the read-only REST progress boundary. Cross-linked from all four existing LearnDash skills.

### Updated — `woocommerce/wcs-data-model-switching-gifting`

Three 9.1 sections. **Paying an existing switch order**: `WCS_Cart_Switch::maybe_setup_cart()` rebuilds the cart only after order key `hash_equals()`, pending/failed status, a real switch relation *and* payload, login, `pay_for_order` on the order, `switch_shop_subscription` on every referenced subscription, and a bidirectional match between relation results and every `_subscription_switch_data` entry — an order key or payment capability alone is not authorization (full checklist in `switching-reference.md`). **HPOS-safe data copying**: values returned from `wc_subscriptions_subscription_data` / `..._renewal_order_data` / `wc_subscriptions_object_data` are copied without an extra `maybe_unserialize()` pass on HPOS while CPT values are decoded after the filters run — return the destination setter's PHP type, never pre-serialize, and regression-test both storages when a text field is itself serialized-looking. **Trash and restore**: restoring a parent restores trashed child subscriptions on both storages; on CPT, 9.1 restores to the recorded `_wp_trash_meta_status` instead of WordPress's `draft` (which `WC_Subscription` would expose as `pending`); never overwrite that meta or bypass `wp_untrash_post()`.

### Updated — `woocommerce/wcs-subscription-plans-apfs`

Four additions. Legacy `subscription` / `variable-subscription` product types are off by default since 9.0 and 9.1 **removes the obsolete activation walkthrough** that pointed at them — never use the presence of that onboarding UI as a feature check. `subscription_payment_sync_date` is always an **object** on the REST boundary (`{"day":0}` disabled, `{"day":N}` week/month, `{"day":N,"month":M}` yearly with a calendar-valid non-leap date); 9.1 fixes the admin path but API clients must still send a valid pair. New **sign-up-fee display filtering** section: APFS plan rows now pass fees through `woocommerce_subscriptions_product_sign_up_fee` with a third `$scheme` argument while native WCS still fires it with two — a required third parameter can fatal, so declare it optional. The long reference moved to `references/headless-admin-reference.md` (progressive-disclosure layout) and gained the renewal-alignment REST shape table.

### Updated — `woocommerce/wcs-rest-api`

9.1 tightens two boundaries. **Object-level relationship reads**: `/subscriptions/<id>/orders` omits related orders the caller cannot read and `/orders/<id>/subscriptions` omits subscriptions failing `shop_subscription` read permission — a collection-level capability is not a substitute in custom aggregate endpoints. **Payment-meta allowlist**: the v2/v3 controllers overlay request values only onto table/key slots declared for that gateway by `woocommerce_subscription_payment_meta`; unknown keys are ignored, malformed declarations are not written, and an empty/non-array `payment_details` returns an empty meta set without querying gateways — `post_meta` / `user_meta` is a gateway-declared shape, not a metadata tunnel. Also documents that `WCS_REST_Payment_Method_Meta` is an internal controller trait, not an extension base.

### Updated — `woocommerce/wcs-renewal-scheduler`

The 9.0 date-validation section becomes **9.0-9.1**: the admin schedule form now posts the render-time subscription status and skips schedule writes if the status changed meanwhile — preserve that guard in custom/extended editors, because a stale pending-cancel form can otherwise restore cancelled/end dates and delete `next_payment`. When an active subscription is legitimately saved, the 9.1 editor deletes a stale cancelled date first, so a corrupted schedule can be repaired. Cross-references the new `wcs-cart-checkout-coupons` for renewal-cart reconstruction and block payment totals.

### Updated — `woocommerce/wcs-health-check-processing`

The external web-cron route is **registered only while `woocommerce_subscriptions_external_trigger_enabled` is `yes`** — with Web cron off, a request gets route-not-found rather than a public disabled endpoint. 9.1 also fixes first-time enablement (URL/token generated on the first settings save) and makes the regeneration confirmation a one-shot user-scoped notice, so a missing URL on 9.1 is a configuration/cache problem, not expected bootstrap behavior — do not build a resave/regenerate workaround. Routine **skipped dedicated-queue runs are no longer logged as failures**: alert on explicit error context and stalled actions, not on a skipped-rotation message.

### Updated — `woocommerce/wcs-subscription-hooks`

Adds the 9.1 REST payment-meta allowlist note next to the existing `woocommerce_subscription_validate_payment_meta` / `..._{gateway_id}` argument-count rules, and cross-references `wcs-cart-checkout-coupons` for initial/recurring cart contexts, WCS coupon types, recurring fees, pseudo renewal coupons, and block checkout totals.

### Updated — `woocommerce/wcs-subscription-downloads`

The direct-SQL permission-deletion defect (orphan `wc_download_log` rows after revoke/regrant, no foreign-key cascade) was **rechecked against 9.1.0 source and still reproduces** — the entry is now version-accurate rather than reading as a fixed 9.0.1 issue.

### Updated — `woocommerce/wc-stripe-subscriptions`

Re-verified for WooCommerce Subscriptions **9.1.0** (Stripe Gateway 10.8.5, WooCommerce 11.0.0); description and `wp-skills-woocommerce-subscriptions-version-tested` updated, guidance unchanged.

### Updated — `learndash/learndash-group-access`

New **Managed Groups auto-enrollment (5.1.8+)** section: with `groups_autoenroll_managed` enabled, a Group Leader's effective group IDs are the *union* of explicit `learndash_group_users_*` memberships and `learndash_get_administrators_group_ids()` — before 5.1.8 the managed branch *replaced* explicit memberships, so custom portals and caches must stop reproducing the old behavior. Documents the one-minute `learndash_user_groups_{$user_id}` transient, the bypass argument, and the 5.1.9 gap where `ld_update_group_access()` clears that cache but `ld_update_leader_group_access()` does not — invalidate explicitly with `LDLMS_Transients::delete()` after leader, hierarchy, or setting changes.

### Updated — `learndash/learndash-rest-api`

Two source-verified additions. **Course custom pagination (5.1.7+)**: `lessons_per_page`, `lesson_per_page_custom`, and `topic_per_page_custom` need positive integers; empty/zero normalizes to the global setting and then to `LEARNDASH_LMS_DEFAULT_WIDGET_PER_PAGE`, so zero is not "show all" — disable custom pagination to inherit globals. **Progress routes are read-only**: in 5.1.9 `/users/{id}/course-progress`, `/{course}`, `/{course}/steps`, and `/{course}/exam` register no general write method — do not infer a PATCH contract from the response schema; authorize the actor and call LearnDash's completion APIs instead.

### Updated — `learndash/learndash-course-access`

Re-grounded on 5.1.9 (including the still-forced `$bypass_transient` in `learndash_user_get_enrolled_courses()`), with a cross-reference to the new `learndash-course-progress` for step completion, status, resets, activity, and incomplete-step navigation.

### Updated — `learndash/learndash-woocommerce-access`

Re-verified against LearnDash WooCommerce 2.0.2 + LearnDash LMS 5.1.9, and the combined `wp-skills-plugin-version-tested: "LearnDash WooCommerce 2.0.2 + LearnDash LMS 5.1.6.1"` string split into a clean `"2.0.2"` plus a new `wp-skills-learndash-version-tested: "5.1.9"` key (the old prose value did not match the validator's version-shape rule). Cross-references the progress skill for distinguishing order-driven access from resetting or completing learner progress.

### Housekeeping

`learndash/README.md` intro and rows rewritten around the access-versus-progress split; `woocommerce/README.md` gains the `wcs-cart-checkout-coupons` row; root README counters bumped (skills 233 → 235, plugins unchanged at 30 — both new skills use existing `sfwd-lms` / `woocommerce-subscriptions` products) and the Subscriptions / LearnDash structure rows extended. `wcs-subscription-plans-apfs/headless-admin-reference.md` was superseded by `references/headless-admin-reference.md` and removed. Three in-batch SKILL.md files had their accent-stripped `wp-skills-author: "Soczo Kristof"` normalized back to `"Soczó Kristóf"` (`wc-stripe-subscriptions`, `wcs-data-model-switching-gifting`, `wcs-rest-api`); 10 untouched skills still carry the ASCII form and remain for a separate sweep. `skills-index.json` regenerated; all touched skill folders pass `node .github/scripts/validate-skill.js --all` and the official `agentskills validate` reference tool.

## 2026-08-06 (fluentcart: new FluentCart developer-extension domain)

New domain `fluentcart/` — **14 skills** for building and auditing third-party extensions, gateways, integrations, headless clients, and migrations against **FluentCart**. Grounded against the installed FluentCart Free 1.6.0, FluentCart Pro 1.6.0, and FluentCart Migrator 1.0.0 source on WordPress 7.0.2 / PHP 8.3.30, with runtime smoke tests in a mixed-plugin environment that selected Action Scheduler 4.0.0. Every skill marks its Free / Pro / Migrator boundary.

The batch's recurring warning is **documentation drift**: FluentCart's public developer documentation is orientation, not a versioned contract. The 1.6.0 runtime route inventory is `/fluent-cart/v2` and does not register the documented generic `/cart/add`, `/cart/update`, `/cart/remove` examples; gateway registration demands more metadata and response structure than the shortest public example shows; and accepted coupon enums do not prove a calculation implementation exists behind them. The affected skills therefore require a source/runtime inventory after every upgrade.

### Added — `fluentcart/fluentcart-extension-architecture`

Design and audit an addon against the real 1.6.0 bootstrap, the hybrid WordPress-post / custom-table (`fct_*`) data model, integer minor-unit money, store mode, and the public helper APIs. Covers `fluentcart_loaded` vs `fluent_cart/init` timing, choosing between hooks, models, Resource APIs, REST, or plain WordPress APIs, and the direct-write / cache / version-boundary errors that corrupt commerce records.

### Added — `fluentcart/fluentcart-products-inventory`

Extend products, details, variations, pricing, custom attributes, taxonomies, downloadable flags, and bundles with correct parent/child identity. Covers `ProductResource` / `ProductVariationResource`, `product-categories` / `product-brands` sync, the `product_updated`, `product_variations_changed` and `product_stock_changed` events, server-owned prices, atomic stock movements, and why direct `fct_product_*` writes desynchronize inventory.

### Added — `fluentcart/fluentcart-cart-checkout`

Add cart mutations, custom/ghost items, fees, checkout fields, and validation without letting the browser choose price, entitlement, stock, shipping, tax, or ownership. Covers `CartResource`, the `cart_hash` / `fct_cart_hash` trust boundary, `fluent_cart_checkout_routes`, `fluent_cart_place_order`, the `fluent_cart/cart/*` and `fluent_cart/checkout/*` hooks, recalculation, rate limiting, MySQL cart locking, retry behavior, and duplicate-submit protection.

### Added — `fluentcart/fluentcart-orders-transactions`

Read and mutate orders, order items, transactions and refunds through the lifecycle services, with independent order / payment / shipping statuses. Covers `fct_orders` and `fct_order_transactions`, choosing between `order_created`, `order_paid`, `order_paid_done`, `order_payment_failed`, `order_refunded` and the dynamic status hooks, webhook reconciliation, and replay-safe fulfillment that survives duplicate settlement.

### Added — `fluentcart/fluentcart-payment-gateways`

Implement a third-party gateway on `AbstractPaymentGateway` / `PaymentGatewayInterface` with `BaseGatewaySettings`, `PaymentInstance`, and `GatewayManager`. Covers `fluent_cart/register_payment_methods`, the required `meta()` / `fields()` metadata, `makePaymentFromPaymentInstance()`, `handleIPN()`, the `fluent_cart_load_payments_*` frontend confirmation events, signed webhooks and idempotency, refunds, saved methods, off-session renewal charging, and the "visible but cannot settle" failure mode.

### Added — `fluentcart/fluentcart-subscriptions-renewals`

Model recurring plans across automatic, manual and system collection, and across gateway-managed vs store-managed billing. Covers the `Subscription` model, renewal invoices, `SystemChargeService` / `RenewalService`, saved-method system charges, off-session retries and dunning, pause / resume / cancel / reactivate, `subscription_activated` / `subscription_renewed` / `renewal_paid`, next billing dates, installments, and access tied to recurring validity.

### Added — `fluentcart/fluentcart-customers-portal`

Resolve FluentCart customers as their own identity rather than as WP users. Covers `Customer` / `CustomerResource`, `getCurrentCustomer()`, `fct_customers`, email/user ownership enforcement on customer-profile routes, `fluent_cart_api()` customer-dashboard endpoint registration, portal menus, merges, guest linking and email changes, and isolating the request-static caches that break long-running tests which switch users.

### Added — `fluentcart/fluentcart-downloads-storage`

Configure product downloads, order permissions and subscription/license gating, then deliver files without exposing paths. Covers `ProductDownload`, `OrderDownloadPermission`, `generateDownloadFileLink()`, `FileDownloader`, expiring order-bound links, download limit/expiry logs, `fluent_cart/product_download/can_be_downloaded`, and extending Local / S3 or Pro R2 storage via `fluent_cart/register_storage_drivers`.

### Added — `fluentcart/fluentcart-coupons-discounts`

Build fixed, percentage and virtual coupons with eligibility rules, priority/stacking, per-customer usage limits, recurring discounts and order snapshots. Covers `CouponResource`, `DiscountService`, `fct_coupons`, `fct_applied_coupons`, `fluent_cart/coupon/resolve_coupons`, `can_use_coupon`, `will_skip_item`, `discount/pre_apply` — and warns that an accepted coupon enum does not prove a calculation implementation.

### Added — `fluentcart/fluentcart-shipping-tax`

Extend shipping zones, methods and classes plus tax classes and rates, including checkout address matching. Covers `ShippingMethod`, `ShippingZone`, `TaxCalculator`, `TaxManager`, `TaxModule`, `fct_shipping_methods`, `fct_tax_rates`, inclusive / exclusive / mixed pricing, compound and shipping tax, per-variation overrides, carrier quotes, taxable fees, EU VAT validation via `fluent_cart/tax/validate_eu_vat_number`, reverse charge, and historical order tax snapshots.

### Added — `fluentcart/fluentcart-rest-headless`

Build REST / AJAX, headless, mobile and external clients against the **source-verified** `/fluent-cart/v2` route inventory. Covers FluentCart router policies, WordPress cookie/nonce and application-password authentication, customer ownership, public checkout endpoints and cart-hash trust, custom `register_rest_route` resources, schema validation, pagination, throttling, cache resets — and the documentation drift that makes re-inventorying mandatory after upgrades.

### Added — `fluentcart/fluentcart-integrations-jobs`

Build product/global integration feeds and CRM / LMS / webhook automations on `BaseIntegrationManager`, dispatched through `fct_scheduled_actions` plus Action Scheduler. Covers `fluent_cart/integration/order_integrations`, `integration/run/*` handlers, exact commerce triggers, `order_paid_done` provisioning and revoke events, provider idempotency, retries and replay protection, logs, scheduled cleanup, and diagnosing stuck pending/running jobs.

### Added — `fluentcart/fluentcart-licensing-pro`

Extend the Pro Licensing module's entitlement lifecycle: license generation, site activation limits, activation/deactivation, customer and admin access, subscription validity, refunds, update checks and protected package delivery. Covers `LicenseManager`, `LicenseHelper`, `fct_licenses`, `fct_license_activations`, the `fluent_cart_action_*` license endpoints, legacy EDD-compatible clients, local/staging activations, and license migrations — with explicit credential/token caveats.

### Added — `fluentcart/fluentcart-migration`

Run or extend migrations into FluentCart with the Migrator companion (EDD 3.x) or the Free-core WooCommerce migrator — and tell the two apart, since the companion UI lists WooCommerce and SureCart as "coming soon". Covers source-to-target ID maps, resumable batches, WP-CLI, monetary transforms, recount / reconciliation, legacy endpoint continuity, rollback, and destructive reset controls.

New-domain wiring: `fluentcart` added to the domain allow-lists in `.github/scripts/validate-skill.js` and `.github/scripts/build-skill-pr.js` and the `new-skill.yml` domain dropdown, plus a `fluentcart/README.md`, the root README structure row, and the counters (skills 219 → 233, plugins 28 → 30 — `fluent-cart` and the `fluent-cart-migrator` companion are distinct products; `fluent-cart-pro` folds into its base tier). `skills-index.json` regenerated (domains 22 → 23).

## 2026-08-06 (woocommerce + plugin-scaffold: WooCommerce 11.0 / Action Scheduler 4.0 re-grounding, 3 new skills)

The largest re-grounding batch so far: **three new WooCommerce skills** plus **32 updated skills** re-verified against **WooCommerce 11.0.0** (with bundled **Action Scheduler 4.0.0**), **WooCommerce Stripe Gateway 10.8.5**, and **WooCommerce Subscriptions 9.0.1**. Every touched `wp-skills-plugin-version-tested` / `wp-skills-woocommerce-version-tested` value moved to the installed release source, and `wp-skills-last-updated` to `2026-08-05`. Four long code blocks were also split out into `references/` files to keep the SKILL.md bodies within the spec's progressive-disclosure guidance.

The two changes most likely to break existing extension code are **Action Scheduler 4.0's args-aware `$unique`** (3.x suppressed by hook+group only) and **WooCommerce 11.0's `product_instance_caching`** request cache (on by default for new installs).

### Added — `woocommerce/wc-product-crud-cache`

Read and write products through `WC_Product` CRUD while accounting for WooCommerce 11.0's `product_instance_caching` request cache — cloned reads, view vs edit context, invalidation on CRUD and on WordPress post/meta API writes (and the raw-SQL hole that bypasses both), variation-parent synchronization, taxonomy recount filtering, bounded imports, and a test matrix with the feature enabled *and* disabled. Use when code calls `wc_get_product()`, imports catalogs, or reports stale product values.

### Added — `woocommerce/wc-abandoned-cart-recovery`

Integrate with (or suppress) WooCommerce 11.0's experimental, default-off `abandoned_cart_recovery` checkout-recovery email — the three activation layers (feature / email / automation gate), manual order-edit action vs the two-hour Action Scheduler send, eligible pending and checkout-draft statuses, duplicate-provider suppression when an extension already sends recovery mail, the secret recovery URL, unsubscribe/privacy behavior, and HPOS-safe order access. It is an email around an existing order, not a generic serialized cart store.

### Added — `woocommerce/wc-extension-upgrade-audit`

Audit an extension against an *exact* WooCommerce release instead of bumping the `WC tested up to` header: diff the installed source, classify public vs `Internal\` contracts, and check hooks, CRUD timing, REST/Store API schemas, feature gates, templates, taxonomies, Action Scheduler, admin surfaces, caches, and companion gateways, then confirm with disposable runtime smoke tests. Ships `references/woocommerce-11.md` — a targeted 10.9 → 11.0 breakpoint checklist.

### Updated — `plugin-scaffold/wp-action-scheduler` (Action Scheduler 3.9.3 → 4.0.0)

Re-grounded against the Action Scheduler 4.0.0 copy bundled with WooCommerce 11.0. The substantive change is **`$unique` identity**: the 4.0 DBStore suppresses an insert only for a matching pending/running `hook + group + encoded args`, where JSON key order and scalar types are part of the identity — 3.x checked hook and group only, so a pending job for order 10 could block order 11. Per-entity jobs with canonical args are now legitimate `$unique` users; mixed 3.x/4.x runtimes still need an exact-args `as_has_scheduled_action()` compatibility guard, and no version makes the *callback* exactly-once. Two new sections: **table ownership and uninstall** (the four queue tables are shared infrastructure — cancel only your own group, never drop the tables from a distributed uninstaller) and **action/log retention in 4.0** (a dedicated ~03:00 daily cleanup action with bounded batches; 31-day completed/canceled retention via `action_scheduler_retention_period`, three 31-day months for failed via `action_scheduler_retention_period_for_failed`, switchable with `action_scheduler_enable_failed_action_cleanup` — so failed rows and logs are temporary diagnostics, not audit storage). `references/api-patterns.md` drops the obsolete `ReflectionFunction` arity probe; `references/operational-debugging.md` corrects `wp action-scheduler system data-store` to `wp action-scheduler data-store`.

### Updated — `plugin-scaffold/wp-plugin-cron`

The native-cron API walkthrough (activation/runtime/deactivation example, `WP_Error` handling, argument-sensitive deduplication, one-shot scheduling) moved into the new **`references/native-wp-cron-patterns.md`**, leaving a summary in the body. The Action Scheduler comparison table and graduation guidance were corrected for AS 4.0 (`$unique` is now args-aware; failed one-offs are not auto-retried).

### Updated — `woocommerce/wc-action-scheduler-jobs`

Rewritten around Action Scheduler 4.0. The headline misconception flips: the old "`$unique` is hook+group, so use exact-args checks" guidance is replaced by "4.0 keys on `hook + group + encoded args` — but that is *queue-entry* deduplication, not exactly-once execution". Adds mixed AS3/AS4 compatibility rules, the 4.0 cleanup/retention model (and the new mistake "treating failed rows as permanent evidence"), and **shared-table uninstall ownership** — WooCommerce 11.0 deliberately preserves Action Scheduler tables on uninstall unless the site owner defines `WC_REMOVE_ACTION_SCHEDULER`, and an extension must never define it. Retry telemetry, batching, and the verified WP-CLI command tree moved to **`references/retries-batches-cli.md`**.

### Updated — `woocommerce/wc-hpos-compatibility`

Adds the WooCommerce 11.0 distinction between `OrderUtil::custom_orders_table_data_sync_is_enabled()` (cheap setting read) and `OrderUtil::is_custom_order_tables_in_sync()` (real in-sync check that can query pending work) — different questions, different cost. New section on the **11.0 multi-status query optimization**: eligible `wc_get_orders()` multi-status queries are rewritten as `UNION ALL` branches so the `type_status_date` index serves each status, `woocommerce_orders_table_query_status_union_optimization` can only alter the enable decision after core's structural checks, and any `woocommerce_orders_table_query_sql` callback that changes the SQL disables the rewrite entirely. Also documents 11.0's acceptance of extension-injected **virtual order-meta rows** without `meta_id` via `woocommerce_data_store_wp_post_read_meta` — a read projection only (ID `0`, not persisted, never updated/deleted as a real row).

### Updated — `woocommerce/wc-order-lifecycle-and-items`

Four verified WooCommerce 11.0 behaviors. (1) **`remove_order_items()` now defers the database delete to the next `save()`** — the in-memory order clears immediately, so `woocommerce_remove_order_items` and `woocommerce_removed_order_items` no longer bracket one synchronous call; passing anything but a valid item-type string or `null` triggers a doing-it-wrong notice and leaves state unchanged. (2) **`wc_maybe_increase_stock_levels()` now also runs on `woocommerce_order_status_failed`**, restoring inventory reduced while an async-payment order sat on-hold. (3) Custom stored order-status keys are bounded by a 20-character schema limit measured in **bytes including the `wc-` prefix** (keep the unprefixed slug ≤ 17 ASCII chars); 11.0 emits a doing-it-wrong notice on CPT-backed saves but the schema limit still applies. (4) Prefer `wc_reserve_stock_for_order()` over the internal `ReserveStock::reserve_stock_for_order()`, whose omitted duration now silently defaults to 60 minutes — plus the fractional-stock note that 11.0 preserves sub-`1` positive quantities only when `intval` on `woocommerce_stock_amount` was genuinely *replaced* by `floatval`, not merely appended after it.

### Updated — `woocommerce/wc-store-api`

Five WooCommerce 11.0 additions. **Collection-count bounds**: `GET /products/collection-data` now caps `calculate_attribute_counts` and `calculate_taxonomy_counts` at 25 entries each at schema validation, and normalizes/deduplicates requested taxonomies — clients must handle the validation error rather than fanning out. **Additional checkout fields** must be registered on `woocommerce_init` or later (earlier calls now warn about premature translation loading), with the `namespace/name` ID rule, the `contact`/`address`/`order` locations (`additional` deprecated), and 11.0's fix for phone/postcode/state-shaped fields outside billing/shipping fieldsets. **JSON input is already unslashed** — never blanket-`wp_unslash()` values from `get_json_params()` or additional-field callbacks. **Paying an existing order** (`POST /checkout/<order-id>`) validates the submitted address before persisting either the order or `WC()->customer`, so extension hooks must preserve that boundary. **Disclosure guards**: a variation is no longer returned when its parent is missing/unpublished, and review collections exclude reviews of unpublished products.

### Updated — `woocommerce/wc-customer-and-sessions`

WooCommerce 11.0 **no longer treats account creation or login as proof for claiming matching historical guest orders** — core calls `wc_update_new_customer_past_orders()` only after the account email is verified. Documents the two stable hooks (`woocommerce_customer_email_verified`, `woocommerce_customer_verify_email_notification`), the rule that `$verify_url` is a secret single-use bearer URL that must never be logged or persisted, and that `_wc_email_verified` / `_wc_email_verification_key` / the `Internal\CustomerEmailVerification` namespace are not extension contracts. Also warns that `WC_Customer::get_meta_data()` is not a safe wholesale disclosure source (11.0 additionally excludes WordPress's `infinite_scrolling` preference) — REST/export/headless surfaces need an explicit allowlist.

### Updated — `woocommerce/wc-emails-classic`

Three WooCommerce 11.0 email changes: the new `woocommerce_order_status_pending_to_cancelled_notification` dispatcher hook (extensions that hand-rolled that notification must now deduplicate or administrators get two emails); the `woocommerce_notify_backorder` setting plus the per-product `woocommerce_should_send_backorder_notification` filter (which suppresses only core's internal stock-recipient mail — not backorder eligibility, shopper-facing copy, or custom emails); and the preview-only `woocommerce_email_preview_show_shipping_details` filter, which must tolerate a `null` order/email type and never leaks into real transactional templates. Cross-references the new `wc-abandoned-cart-recovery`.

### Updated — `woocommerce/wc-variations-data`

Adds WooCommerce 11.0 `product_instance_caching` (enabled for new installs, previous state preserved on upgrade — CRUD and WordPress post/meta writes invalidate it, raw SQL does not; never assume repeated `wc_get_product()` calls return the identical PHP object), the matching-variation AJAX endpoint's refusal to expose a non-published parent to users who cannot edit it, and REST v3 `image_size=<registered-size>` on `wc/v3/products` and `.../variations` collections (affects generated URLs and `srcset`/`sizes` only, never stored attachment IDs, defaults to `full`). Cross-references the new `wc-product-crud-cache`.

### Updated — `woocommerce/wc-variation-gallery`

Corrects the feature check. Reading `wc_feature_woocommerce_additional_variation_images_enabled === 'yes'` is now wrong: in WooCommerce 11.0 an **absent** option can still mean enabled, because stores in remote variant buckets 1–6 of 120 (5%) are switched on as a canary cohort. Use `FeaturesUtil::feature_is_enabled( 'variation_gallery' )`, which resolves the cohort-derived default, and do not import `Internal\VariationGallery\Package`.

### Updated — `woocommerce/wc-product-attribute-swatches`

Adds the WooCommerce 11.0 **attribute slug byte limit** — `wc_get_attribute_slug_max_byte_length()` (currently 29) validated with `strlen()`, so counting characters or hard-coding a limit can still produce an invalid `pa_*` taxonomy or a normalized-slug collision; return `wc_create_attribute()`'s `WP_Error` instead of truncating. Also documents the dynamic `visual` property (`{ type, value }`, types `color` / `image` / `none`) that core adds to term objects passing through `woocommerce_json_search_found_product_attribute_terms`, and why it must be read defensively. The classic-theme PHP filter and JS synchronization code moved to **`references/classic-rendering.md`**.

### Updated — `woocommerce/wc-variations-pricing-filters`

Adds WooCommerce 11.0's `woocommerce_variable_product_taxes_influence_price` filter: core uses taxability and configured rates to decide whether opposite display-tax variants need separate price-cache entries, so an extension whose displayed prices differ by country/tax context where Woo has no configured rates must force the split. It complements — never replaces — adding every extension-owned pricing dimension to `woocommerce_get_variation_prices_hash`.

### Updated — `woocommerce/wc-rest-api-v4`

The `wc/v4` release gate **did not open in WooCommerce 11.0** — `includes/react-admin/feature-config.php` still sets `rest-api-v4` to `false`, so the controllers ship but the core namespace stays unregistered. Adds the latent `POST /wc/v4/refunds/preview` route: it calculates only (no `WC_Order_Refund`, no gateway call, no restock) yet deliberately reuses the create-refund permission check so read-only credentials cannot probe refundable state; documents the per-line `line_item_id` + quantity-or-`refund_total` shape, the formatted-decimal-string response with `max_refundable`, and core's rejection of non-positive or over-refundable previews. `reference.md` re-verified against 11.0.0 with the new route added.

### Updated — `woocommerce/wc-shipping-method`

WooCommerce 11.0 registers `product_shipping_class` with `public => false`, `rewrite => false`, and no frontend query var. Assignment, `WC_Product::get_shipping_class_id()`, rate calculation, and admin management are unaffected; what disappears is the public archive and public taxonomy discovery. Do not build customer-facing URLs, sitemap entries, or frontend queries on it — `woocommerce_taxonomy_args_product_shipping_class` can restore the old visibility for a site-specific need, but a new public classification feature belongs in its own extension-owned taxonomy.

### Updated — `woocommerce/wc-logging`

WooCommerce 11.0 writes file-v2 context JSON **without adding or removing slashes** and preserves unescaped Unicode and URL slashes — so `addslashes()` / `stripslashes()` around logger context is now actively wrong. File-v2 retention cleanup also scans and deletes expired files in batches of 100 and continues past vetoed files, so a retention filter that preserves one file no longer causes later expired pages to be skipped.

### Updated — `woocommerce/wc-cart-checkout-classic`

Adds the WooCommerce 11.0 phone-handling split — `WC_Validation::is_phone_format()` (shape), `WC_Validation::is_phone()` / `woocommerce_validate_phone` (country-aware acceptance), and `wc_format_phone_number()` / `woocommerce_format_phone_number` (normalization) — with requiredness as a fourth, separate concern and the rule that formatting neither validates nor proves ownership. Exact filter signatures in the new **`references/phone-validation.md`**.

### Updated — `woocommerce/wc-admin-inline-scripts`

WooCommerce 11.0 **retires the in-core beta product editor**. Adds a boundary section: do not target its removed slots, feature flags, React routes, or private data stores just because older examples exist; the stable core product-edit surface is the classic editor and its documented PHP hooks, and separate experimental editor packages need their own version-checked compatibility contract.

### Updated — `woocommerce/wc-downloadable-products`

WooCommerce 11.0 resolves root-relative download paths against a **relocated or custom `WP_CONTENT_DIR`** and requires a path-segment boundary, so `/application` no longer falsely matches an `/app` content dir. Extensions must stop assuming a literal `/wp-content`, slicing a hard-coded 11 characters, or duplicating core's filesystem resolution — store paths through product CRUD and let `WC_Product_Download` resolve and validate them. Mirrored in `references/core-download-contract.md`.

### Updated — `woocommerce/wc-payment-gateway`

Corrects a wrong claim: the `wc-api` / `woocommerce_api_*` callback mechanism is **not** deprecated or removed in WooCommerce 11.0 — core still uses it. WP REST remains the recommendation for explicit methods, schemas, and response handling, but for the right reasons.

### Updated — `woocommerce/wc-stripe-webhooks` (Stripe Gateway 10.8.5)

Two verified 10.8.5 behaviors. The stored pending-webhook count is now updated **only after signature validation succeeds**, and invalid array/object/non-digit values are ignored rather than persisted — custom webhook code must not write health state from an unverified payload. And before marking a Checkout Session paid, the gateway **verifies settlement amount and currency** against the Woo order across both Stripe schemas (pre-`2025-03-31.basil` `currency_conversion.*` vs Basil top-level `currency` / `amount_total` with buyer-facing figures in `presentment_details`); on a missing or mismatched value it refuses completion, writes a diagnostic order note, and moves the order to `on-hold` so unpaid-pending cancellation cannot restock a payment Stripe may already have captured. Treat that state as manual reconciliation — never auto-`payment_complete()` or rewrite the total. Also fixes the CLI examples (`wp action-scheduler action list`, not `wp action-scheduler list`) and extends the test matrix.

### Updated — Stripe / Subscriptions version re-verification

- **`woocommerce/wc-stripe-add-payment-method`** (+ `reference.md`) — Stripe 10.8.5 on WooCommerce 11.0.0; the condensed template selector map gains the WooCommerce 11.0 `aria-label` on the payment-methods list, with a note that selector compatibility does not excuse dropping the accessible name.
- **`woocommerce/wc-stripe-future-payments`** (+ `references/stripe-future-payment-lifecycle.md`) — re-verified against Stripe 10.8.5 / WooCommerce 11.0.0.
- **`woocommerce/wc-stripe-link-payments`** (+ `references/link-contract.md`) — re-verified; the `WC_Payment_Token_Link::get_payment_method_type()` null quirk (setter writes an undeclared prop) **still** reproduces in 10.8.5, so `get_type() === 'link'` remains the classification rule.
- **`woocommerce/wc-stripe-subscriptions`** — Stripe 10.8.5, WooCommerce Subscriptions 9.0.1, WooCommerce 11.0.0.
- **`woocommerce/wcs-health-check-processing`** — WooCommerce 11.0.0 with a new `wp-skills-action-scheduler-version-tested: "4.0.0"` metadata key; CLI example corrected to `wp action-scheduler action list`.

### Updated — version-bump-only re-verification

Re-verified against WooCommerce 11.0.0 with no behavioral change to the guidance: `wc-checkout-block-payment-method` (+ `references/blocks-payment-lifecycle.md`), `wc-coupon-dynamic`, `wc-coupon-types-rules` (+ `references/coupon-contract.md`), `wc-payment-tokens`, `wc-product-search-select`, `wc-sequential-order-numbers-pro`, `wc-shipping-providers`.

### Housekeeping

`woocommerce/README.md` and `plugin-scaffold/README.md` rows rewritten for the new and re-scoped skills; root README structure row extended and counters bumped (skills 216 → 219, plugins unchanged at 28 — the new skills are all `woocommerce`). Four in-batch SKILL.md files had their accent-stripped `wp-skills-author: "Soczo Kristof"` normalized to the canonical `"Soczó Kristóf"` (`wp-action-scheduler`, `wc-stripe-add-payment-method`, `wc-stripe-subscriptions`, `wc-stripe-webhooks`); 12 untouched skills still carry the ASCII form and are left for a separate sweep. `skills-index.json` regenerated. All 35 touched skill folders pass both `node .github/scripts/validate-skill.js --all` (0 errors) and the official `agentskills validate` reference tool.

## 2026-07-21 (tooling note: sync-skills.sh added)

Added `scripts/sync-skills.sh` — a small consumer helper that syncs the collection (or selected domains) into a local skills directory straight from `skills-index.json`, with no clone and no fork. It is not a skill; see the README ["Staying up to date"](README.md#staying-up-to-date) section for usage and the trust model. Changes to this helper script are not tracked in this changelog — the changelog covers the skill collection itself.

## 2026-07-21 (jetsmartfilter: new JetSmartFilters developer-integration domain)

New domain `jetsmartfilter/` — five skills for integrating and extending **JetSmartFilters** (`jet-smart-filters`) from a third-party plugin, grounded against the locally installed JetSmartFilters 3.8.3.1 source (the plugin is not in the wp-skills index). The frontend event bus ships minified, so source-derived event contracts should be re-smoke-tested after plugin upgrades.

### Added — `jetsmartfilter/jsf-overview`

Router skill: map a JetSmartFilters integration to the correct layer — filter, provider, query ID, listing, frontend event, or extension API — before reaching for a hook. Use when planning/reviewing JSF compatibility, diagnosing a filter that targets the wrong listing, or choosing between JSF Listing hooks and a custom provider.

### Added — `jetsmartfilter/jsf-listing-integration`

Connect JSF controls to a native JSF Listing (or another supported listing) with the correct provider, query ID, query variable, apply type, and pagination contract — without provider/query-ID collisions that update the wrong widget or nothing. Covers `content_provider`, `_element_id`, additional providers, pagination, AJAX/reload/mixed filtering.

### Added — `jetsmartfilter/jsf-frontend-events`

Handle the frontend AJAX lifecycle (`ajaxFilters/start-loading`, `ajaxFilters/updated`, `ajaxFilters/end-loading`, `provider/content-rendered`, `jet-filter-content-rendered`) and reinitialize third-party behavior (sliders, galleries, analytics, accessibility) after provider DOM replacement.

### Added — `jetsmartfilter/jsf-query-hooks`

Customize native listing and parsed JSF query arguments with provider/query-ID scoping and input bounds — mandatory constraints, `posts_per_page`, item filtering, plain query variables — via `jet-smart-filters/listing/render` hooks, `query/request`, `query/add-var`, `query/meta-query-row`, and `query/final-query`, without leaking changes across providers or listing instances.

### Added — `jetsmartfilter/jsf-custom-provider-query`

Register an unsupported renderer as a custom provider (`jet-smart-filters/providers/register`, `Jet_Smart_Filters_Provider_Base`) or add a non-post query type to native JSF Listings (`jet-smart-filters/listing/render/query-types/register`) — DOM selectors, filter-arg merging, and pagination statistics.

New-domain wiring: `jetsmartfilter` added to the domain allow-lists in `.github/scripts/validate-skill.js` and `.github/scripts/build-skill-pr.js` and the `new-skill.yml` domain dropdown (also backfilled the missing `rankmath` dropdown option), plus a `jetsmartfilter/README.md`, the root README structure row, and the counters (skills 211 → 216, plugins 27 → 28). `skills-index.json` regenerated.

## 2026-07-21 (wordpress: security-skill reinforcements + plugin-count recount)

Three `wordpress/` security skills reinforced with new failure modes, plus a definitional recount of the root README plugin counter. No new skills (still 211); `skills-index.json` regenerated for the changed descriptions/metadata.

### Updated — `wordpress/wp-file-upload-security`

New section **"Image format conversion and derived-name collisions"**: a unique *source* name does not make a differently-suffixed *target* unique (an existing `photo.webp` does not collide with a new `photo.jpg`), so extension-swap saves can silently overwrite an older attachment. Guidance to run `wp_unique_filename()` against the final target basename, prefer core image-editor output-format hooks, treat `wp_unique_filename()` as name-resolution not an atomic reservation, and preserve the source until the destination is validated. Adds EXIF-orientation normalization before resize/save. Edge-case test list expanded (cross-extension derived-name collisions, EXIF orientations 2–8, conversion failure with source preservation). Tested bumped to WordPress 6.0 – 7.0.2.

### Updated — `wordpress/wp-security-audit`

Adds an **evidence-status** classification separate from severity — *Reproduced* / *Source-proven* / *Environment-dependent hypothesis* — with the rule that an environment-dependent hypothesis must not be presented as a confirmed finding or promoted into a reusable skill rule until reproduced or the runtime contract is verified. Report template gains an `Evidence:` line and a **"Requires environment validation"** section.

### Updated — `wordpress/wp-security-deep`

New deep check **"Rate-limit abuse and global account lockout"** (numbered #10; former #10/#11 renumbered to #11/#12): a login defense can become an unauthenticated DoS primitive when anonymous failures create a global username/email lock that rejects the correct credential from every other client. Invariants — block on a bounded source/identity pair rather than unconditional global denial, enforce at every login entry point, clear the same identifier aliases (username vs email), bound nonexistent-username key creation, keep error responses account-agnostic, apply the TOCTOU atomic-counter guidance — plus a minimum acceptance test. Trigger list and description extended to login throttling / account lockout from unauthenticated failures.

### Changed — root README plugin counter (30 → 27)

Folded paid Pro/tier editions of the same plugin into their base for the `**N plugins**` counter (`elementor-pro → elementor`, `polylang-pro → polylang`, `translatepress-business → translatepress-multilingual`), at the user's request that Elementor Pro not count as a separate product — applied consistently to all Pro/tier pairs. Genuinely separate companion plugins (`polylang-wc`, `learndash-woocommerce`) and the bundled PHP libraries (`action-scheduler`, `better-data`, `better-route`) stay counted; `wordpress` core stays excluded. Skills unchanged (211).

## 2026-07-20 (fluentform: new Fluent Forms developer-extension domain)

New domain `fluentform/` — four skills for extending Fluent Forms (Free `fluentform` + Pro `fluentformpro`) from a third-party plugin without bypassing its parser, lifecycle, ACL, or queue model. Grounded against Fluent Forms Free and Pro 6.2.7 on WordPress 7.0.2; every skill draws an explicit Free/Pro boundary and cites verified Free/Pro source paths (Fluent Forms is not in the wp-skills index).

### Added — `fluentform/fluentform-custom-fields`

Build custom form-builder inputs with the Free-core `BaseFieldManager` contract: `fluentform/loaded` bootstrap, editor component schema, safe frontend rendering, `attributes.name` input mapping, parser registration, conditional-logic support, server-side normalization and validation (`fluentform/render_item_*`, `fluentform/validate_input_item_*`), response formatting, assets, and accessibility — so a field appears correctly in entries, emails, feeds, and conditional rules. Marks the shipped phone/dynamic/chained/repeater/upload implementations as Pro without making the base API look Pro-only.

### Added — `fluentform/fluentform-submission-lifecycle`

Select the correct server-side hook across the real lifecycle (accepted-key parsing → recursive sanitization → validation → response/insert filters → row insert → entry details → `submission_inserted`/feeds → confirmation). Corrects the misleading idea that the post-validation `fluentform/before_insert_submission` action is the normal validation surface, flags the twice-applied `fluentform/submission_form_data` filter, non-transactional side effects, the payment-status boundary, and the Pro partial-draft lifecycle. Notes that in 6.2.7 submission nonce verification defaults off, so a public form is not authenticated by nonce alone.

### Added — `fluentform/fluentform-entries-data`

Read, relate, update, and audit forms/submissions with `fluentFormApi`, `FormFieldsParser`, and the `Submission` / `SubmissionMeta` models under form-scoped ACL. Explains canonical `response` JSON vs the lossy `entry_details` projection, historical field-label drift, side-effecting reads, bounded queries, consistent mutation/deletion hooks, and the separate Pro draft/payment records — for entry reports, exports, dashboards, REST endpoints, and submission metadata.

### Added — `fluentform/fluentform-feed-integration`

Build a configurable connector (CRM, webhook, messaging, storage, external API) with the Free-core `IntegrationManagerController`: global credentials, per-form feed schema and field mappings, conditional execution, smart-code expansion, synchronous vs asynchronous `ff_scheduled_actions` / Action Scheduler dispatch, result logging, retries, and idempotency — instead of firing remote requests directly from `fluentform/submission_inserted`. Documents the exact integration-key vs settings-key hook suffixes.

New-domain wiring: `fluentform` added to the three allow-lists (`.github/scripts/validate-skill.js`, `.github/scripts/build-skill-pr.js`, and the `new-skill.yml` domain dropdown), plus a `fluentform/README.md`, the root README structure row, and the counters (skills 207 → 211, plugins 29 → 30, domains 20 → 21). `skills-index.json` regenerated.

## 2026-07-20 (woocommerce: Checkout Block payment methods + Stripe future payments)

A second WooCommerce batch — two new skills plus six cross-linking updates — closing the Blocks and off-session gaps around the payment skills. Verified against WooCommerce 10.9.4 (Stripe Gateway 10.8.4).

### Added — `woocommerce/wc-checkout-block-payment-method`

Build or audit a Checkout Block payment-method integration as an adapter around a gateway, not a replacement for it. Keeps four layers separate — `WC_Payment_Gateway` (settings/validation/server calls/classic checkout), the `AbstractPaymentMethodType` PHP adapter (registers Block assets + exposes non-secret settings), the JS `registerPaymentMethod()` UI (renders, reports availability, prepares opaque payment data, handles SDK events), and Store API processing — and insists one stable identifier ties `$id` / `$name` / `name` / `paymentMethodId` together. Covers `onPaymentSetup` (not the deprecated `onPaymentProcessing`, and always returning the unsubscribe fn), the two server paths (return `paymentMethodData` to reuse `process_payment()` via the legacy bridge, or own processing through `woocommerce_rest_checkout_process_payment_with_context` with `PaymentContext`/`PaymentResult` — never charge in both), client-secret/SDK confirmation via `PaymentResult::payment_details` + `onCheckoutSuccess`, `savedTokenComponent` receiving a local Woo token ID (resolve/verify server-side), and a classic-vs-Block audit matrix. Cross-refs `wc-payment-gateway`, `wc-store-api`, `wc-payment-tokens`, and the two Stripe skills.

### Added — `woocommerce/wc-stripe-future-payments`

Design or audit Stripe flows that save a reusable method and charge it later, treating save / charge-now / charge-later as three distinct operations with explicit owners. Corrects the common "a SetupIntent also takes the first payment" error: a SetupIntent never charges — use a PaymentIntent with `setup_future_usage=off_session` for charge-and-save, or a SetupIntent followed by separate PaymentIntents. Covers later off-session PaymentIntents (`off_session=true`, `confirm=true`) with idempotency keyed on an immutable installment record (not a timestamp), explicit consent/mandate snapshots, the `wc_stripe_force_save_payment_method` filter (fires with and without an order ID; hiding the save checkbox is itself treated as forced-save; refuses logged-out users), the guest→Customer first-purchase problem, a Woo-accounting model so the Stripe amount and order/refund records agree, SCA-recovery as a normal state, Woo token polymorphism (Link/card/debit — classify by provider type, not ID prefix), and a review checklist. Cross-refs the add-payment-method, Link, webhooks, Action Scheduler, and Subscriptions skills.

### Updated — six payment skills (cross-linking + boundaries)

`wc-payment-gateway`, `wc-store-api`, `wc-stripe-add-payment-method`, `wc-stripe-link-payments`, `wc-stripe-subscriptions`, and `wc-stripe-webhooks` now point at the two new skills and sharpen the boundaries between them — the classic gateway vs the Blocks adapter (`AbstractPaymentMethodType` + `registerPaymentMethod()`), and SetupIntent (save-only) vs PaymentIntent + `setup_future_usage` (charge-and-save). Date bumps to 2026-07-20; `wc-stripe-webhooks` to Stripe Gateway 10.8.4.

Domain + root README rows and the skill counter (205 → 207) updated; `skills-index.json` regenerated (each new skill ships a `references/` file). Plugin count unchanged at 29. The two new skills' `wp-skills-author` was normalized to the canonical accented "Soczó Kristóf".

## 2026-07-20 (woocommerce: Stripe Link + polymorphic payment tokens, coupon & download skills)

A WooCommerce batch — three new skills plus five updates — converging on two themes: **stop assuming every saved payment method is a card**, and **keep coupon / download definition, entitlement, and delivery as separate layers**. Verified against WooCommerce 10.9.4 (Stripe Gateway 10.8.4).

### Added — `woocommerce/wc-stripe-link-payments`

Handle Stripe Link correctly instead of treating every `pm_...` / `stripe` token as a card. Distinguishes the two Link representations — native reusable Link (`type=link`, hydrated as `WC_Payment_Token_Link`, keyed on `link.email`) versus a card used through Link (`type=card` with `card.wallet.type=link`, hydrated as `WC_Stripe_Payment_Token_CC`) — and keeps the identifier layers separate (Stripe method type vs Woo token type vs token class vs the `stripe` gateway ID vs request markers like `express_payment_type=link`). Covers inspecting tokens polymorphically (a verified 10.8.4 quirk: `WC_Payment_Token_Link::get_payment_method_type()` returns `null` because the prop is missing from `extra_data` — classify with `get_type() === 'link'`), letting the gateway own token creation, the Link-vs-Woo-tokenization consent boundary, Payment Element / Express Checkout intent pairing, reconciliation-on-read of `get_customer_tokens()` (email-based dedup means neither Link email nor local token ID is a stable business key), and orders/subscriptions through gateway `stripe`. Cross-refs `wc-stripe-add-payment-method`, `wc-payment-tokens`, `wc-stripe-subscriptions`, `wc-stripe-webhooks`.

### Added — `woocommerce/wc-coupon-types-rules`

The persisted-coupon counterpart to `wc-coupon-dynamic`: implement/extend/audit coupon **types** and rule engines on real `shop_coupon` objects. Covers the complete custom discount-type contract (`woocommerce_coupon_discount_types` registration, product-vs-cart classification via `woocommerce_product_coupon_types` / `woocommerce_cart_coupon_types`, the per-unit `woocommerce_coupon_get_discount_amount` branch that returns a discount not a price, and `woocommerce_coupon_sort` stacking), `WC_Coupon` CRUD with native restrictions, the validation hook family (`woocommerce_coupon_is_valid` / `..._for_product` / `..._for_cart`, `..._get_items_to_apply`, `..._get_apply_quantity`) kept side-effect-free, core usage accounting (tentative concurrency holds, status-driven counts, `_used_by`, idempotent recorded-usage flag), order snapshots via `woocommerce_checkout_create_order_coupon_item`, and deterministic recalculation. Cross-refs `wc-coupon-dynamic`, `wc-cart-checkout-classic`, `wc-store-api`, `wc-order-lifecycle-and-items`.

### Added — `woocommerce/wc-downloadable-products`

Downloadable products and customer download access through the three-layer model: `WC_Product_Download` (what a product can deliver) → `WC_Customer_Download` (who may download which stable file ID, via which order, until when) → `WC_Download_Handler` (does the request pass every check). Core rule: a permission row is not access unless the related order still permits downloads. Covers stable UUID download IDs (replacing one strands old permissions), order-lifecycle grants via `wc_downloadable_product_permissions()` / `wc_downloadable_file_permission()`, safe full regeneration (the table has no unique constraint and `$force` does not purge old rows — delete via the customer-download data store first), reads via `wc_get_customer_available_downloads()`, limits/expiry, bearer-link security, and protected storage (`force` / `xsendfile` / `redirect`). Cross-refs `wcs-subscription-downloads`, `wc-order-lifecycle-and-items`, `wc-rest-api-v4`, `wc-action-scheduler-jobs`.

### Updated — `woocommerce/wc-payment-tokens`

Reframed around polymorphic `WC_Payment_Token` subclasses instead of a CC-centric view: provider reference vs payment credentials, CC / eCheck / custom / Link token shapes, gateway **and type** validation, provider reconciliation-on-read filters, and a new "treat token objects polymorphically" section. The data layer beneath both `wc-stripe-add-payment-method` and the new Link skill.

### Updated — `woocommerce/wc-stripe-add-payment-method` and `woocommerce/wc-stripe-subscriptions`

Both bumped to Stripe Gateway 10.8.4 and extended for native Link: the add-payment-method flow gains a "Link boundary" section (polymorphic Woo tokens, reconciliation/detach/default sync), and the Subscriptions skill gains a "Link token contract" section (native Link vs card-wallet token shapes on renewals and change-payment). `wc-stripe-subscriptions` also drops its combined `wp-skills-plugin` value (`woocommerce-gateway-stripe + woocommerce-subscriptions`) down to `woocommerce-gateway-stripe`, moving the Subscriptions version into a dedicated `wp-skills-woocommerce-subscriptions-version-tested` key.

### Updated — `woocommerce/wc-coupon-dynamic`

Rescoped from "dynamic coupons" to **virtual coupons**: the runtime `woocommerce_get_shop_coupon_data` mechanism, an owned-namespace + single-request-snapshot resolver pattern, side-effect-free validation, canonical manual data, atomic external usage accounting, and order snapshots. The persisted custom-discount-type material moved out to the new `wc-coupon-types-rules`, so the two skills no longer overlap.

### Updated — `woocommerce/wcs-subscription-downloads`

Restructured around the two distinct models: ordinary downloadable items on a subscription product (WC grants/drips per renewal) vs the built-in **Linked Subscription Downloads** feature (the `woocommerce_subscription_downloads` mapping is catalog data with its own permission lifecycle). Adds new-file drip behavior, a line-item display/performance projection, and a regression matrix.

Domain + root README rows and the skill counter (202 → 205) updated; `skills-index.json` regenerated (the three new skills each ship a `references/` file, registered as bundled resources). Plugin count unchanged at 29 — `woocommerce-subscriptions` stays counted via the `wcs-*` skills despite `wc-stripe-subscriptions` dropping its combo `plugin` value.

## 2026-07-20 (docs + CI: woocommerce structure row, GitHub Actions bumps)

Root README `Repository structure` table: the `woocommerce/` domain is now broken out into its own indented sub-rows — WooCommerce Subscriptions (`wcs-*`), WooCommerce Memberships (`wcm-*`), and other extensions (the Stripe gateway, Sequential Order Numbers Pro) — each linking to its section in the woocommerce domain README, instead of one flat row that buried them in prose. The folder layout is unchanged; no skill content changed, so `skills-index.json` and the skill/plugin counts are untouched.

CI maintenance: the GitHub Actions in `.github/workflows/` are bumped to their current majors — `actions/checkout` v4 → v7, `actions/setup-node` v4 → v7, `actions/github-script` v7 → v9 (the pending Dependabot proposals, applied directly on `main` since `contrib` had drifted out of sync). `contrib` was re-synced to `main` afterward.

## 2026-07-20 (lw-plugins: LW LMS v1.6.0 — paid-access filter + source-scoped revocation)

The five `lw-plugins/` LW LMS skills, refreshed for local lw-lms **v1.6.0** (minimum PHP now **8.2**). The release does not add REST routes, JSON schemas, WP-CLI commands, or abilities — it changes the server-side paid-course access decision and adds a source-scoped stored-access revoke to the PHP API. Two of the skills were also split for progressive disclosure.

### Updated — `lw-plugins/lw-lms-backend-extend` (+ new `references/backend-contract-details.md`)

Corrects the earlier v1.5.1 "critical correction" that said `lw_lms_has_course_access` was unreachable for normal paid courses. In v1.6.0 the filter is the **final logged-in paid-course decision**, reached after the complete built-in cascade (access rows → parent subscriptions → variation subscriptions → WooCommerce Memberships → legacy purchases), so a callback can grant *or* deliberately deny — but `open`, `free`, and anonymous paths still return before it, and `CourseTransformer::transform_full()` calls the check twice, so callbacks must stay deterministic and side-effect-free. Adds `AccessRepository::revoke_by_source( $user_id, $course_id, $source, $source_id )` for revoking only an integration-owned grant (the broad `revoke()` still flips the first active row regardless of source; a null `$source_id` revokes every active row for that source). `lw_lms_after_revoke` now also fires once after a successful `revoke_by_source()`. The plugin identity, data model, full public PHP API, settings-tab integration, and expanded wrong/right examples moved into a new `references/backend-contract-details.md`; the access-decision model, hooks, workflows, and critical rules stay in `SKILL.md`.

### Updated — `lw-plugins/lw-lms-rest-frontend` (+ new `references/rest-response-contract.md`)

No route or JSON-schema change. Documents that a server-side `lw_lms_has_course_access` callback can now change the final logged-in paid-course access decision, which flows through `access.has_access`, lesson accessibility, lesson detail, progress writes, attachments, and protected downloads — the client must keep trusting the server response and never reproduce entitlement rules in JavaScript, and a non-deterministic backend callback can make `access.has_access` disagree with lesson/attachment gating in one response (the full-course transformer checks access twice). The request parameters, full JSON shapes, nullable fields, lesson errors, progress validation, and binary downloads moved into a new `references/rest-response-contract.md`; routes, auth, access decisions, and client safety rules stay in `SKILL.md`.

### Updated — `lw-plugins/lw-lms-wp-cli-operations`

The v1.6.0 `AccessRepository::revoke_by_source()` is **PHP-only**: the `wp lw-lms revoke` command still calls the broad `revoke()`, still changes the first active row regardless of source, and exposes no `--source` / `--source-id` selector. Adds the PHP example for source-scoped revocation and clarifies that neither CLI nor PHP stored-row revocation removes live subscription, membership, or legacy-purchase entitlement.

### Updated — `lw-plugins/lw-lms-abilities` and `lw-plugins/lw-lms-learndash-migration`

Version/PHP/date refresh to v1.6.0 / PHP 8.2. The v1.6.0 access-filter and source-revocation work added or changed **no** `lw-lms/*` ability and did **not** alter the `wp lw-lms migrate-learndash` flow; both notes now say so explicitly.

`lw-plugins/` domain README rows updated to v1.6.0; `skills-index.json` regenerated (the two new `references/` files register as bundled resources). Skill and plugin counts unchanged — all five are updates, no new skills.

## 2026-07-15 (wordpress: dependency + data-portability audits, remote control-plane trust)

A coherent batch of two new `wordpress/` audit skills plus five updates, all pulling in one direction: **treat what crosses a trust boundary — a bundled dependency, a remote response, an anonymous beacon, an imported backup, a "paid" page — as untrusted until proven otherwise.**

### Added — `wordpress/wp-dependency-security-audit`

Audit third-party PHP & JavaScript that ships inside a plugin/theme — the code `composer audit` alone can't see. Inventories every production dependency with explicit **exact / inferred / unknown** version confidence (copied minified browser libs, PHP-Scoper/prefixed namespaces, CDN assets, manifest-less forks), uses package-manager audits as *one* input, verifies affected/fixed ranges against current **primary upstream advisories** (not just an aggregator or a repo Security tab returning "none"), then traces reachability — is the affected code loaded, is the vulnerable API called, can attacker-controlled input shape the vulnerable argument — so an *affected version* is never silently promoted to a *confirmed exploit*. Ships a severity guide, SBOM/loading controls (SRI + fixed CDN origins, no dynamic executable updates), false-positive guards, and a report format that keeps "version affected" and "exploit confirmed" as separate fields. Cross-refs `wp-security-deep`, `wp-http-api-client`, `wp-file-upload-security`.

### Added — `wordpress/wp-relational-data-portability-audit`

Audit custom-table export / import / restore / merge / range-deletion for **relational integrity and the recovery contract** — not merely emitting syntactically valid SQL. Core invariant: every exported/imported/retained child and shared dimension still refers to the same logical object, or the operation fails visibly before commit. Covers root selection + dependency closure (don't independently date-filter each related table), why raw auto-increment IDs + `INSERT IGNORE` silently bind children to the wrong parent in a non-empty target and lose rows, source→target ID remapping scoped to the operation, versioned self-describing manifests with counts/digests (a checksum beside attacker-controlled content is corruption detection, not authenticity), validate-and-stage-before-commit, shared-dimension preservation during range deletion (`NOT EXISTS` over `NOT IN`), streaming + decompressed-size caps, and a 10-case verification matrix. Cross-refs `wp-batch-mutation-audit`, `wp-database-performance-audit`, `wp-file-upload-security`.

### Updated — `wordpress/wp-security-deep` (+ new `reference.md`)

New check **#10 "Remote control-plane and executable response trust"**: a valid HTTPS host + auth does not justify executing whatever it returns. Flags remote responses that reach SQL execution, dynamic code/templates/callbacks, capabilities, redirects, or a plugin-update package. Remote-generated SQL isn't made safe by `$wpdb->prepare()` around local placeholders — it hands the DB user's full statement authority to the vendor, and `get_results()` doesn't enforce read-only. Keep executable policy local and versioned; accept only an allowlisted ID + schema-validated params. Private updates need independent metadata/package host validation plus a signature/digest rooted outside the same mutable response. Severity guide gains a **CRITICAL** tier for a realistic remote-control-plane chain that can install PHP or run unrestricted DB statements. The detailed trace/remediation/tests moved into a new `reference.md` (progressive disclosure), and the dependency-CVE "out of scope" note now points at `wp-dependency-security-audit`.

### Updated — `wordpress/wp-http-api-client`

New section **"Keep executable policy out of remote responses"**: classify every response field as data vs control-plane input; a fixed HTTPS host doesn't let a response supply SQL, PHP/callback/path values, an unrestricted update package URL, or an off-allowlist redirect/download host. Prefer a small remote vocabulary (`report_id` + typed params) mapped to local code after strict validation. Adds a test hook for injecting syntactically valid but malicious control fields and a critical-rule line; cross-refs `wp-security-deep` for rating the full chain.

### Updated — `wordpress/wp-rest-api`

New section **"Audit public telemetry and ingestion routes as resource APIs"**: an intentionally-public analytics beacon can still be an IDOR or DoS primitive. Bound raw body bytes and per-request fan-out (dimension get-or-create, per-element inserts, goal eval, email, outbound HTTP all belong to the anonymous request's cost — queue the slow parts), schema every nested value with realistic caps (a 1–2 MiB JSON limit is far too generous for a few metrics), never accept a sequential record ID as proof of ownership (opaque token or server-resolved session + `WHERE id = ? AND session_id = ?`), and return deterministic `400/413/422/429` instead of PHP warnings/5xx.

### Updated — `wordpress/wp-privacy-personal-data`

Two additions. **"Verify the collection boundary"**: capture personal data only after the host workflow has established the event is valid — early hooks (`rest_request_before_callbacks`, priority-0 `wp_ajax_nopriv_*`) run before the target's permission/nonce/spam/business checks, and sanitization doesn't turn a failed submission into a valid collection event. **Re-identification closure**: erase the whole graph, not just the primary row — crosswalk/profile rows keyed by cookie/session/fingerprint/hash let a secondary table re-attach the same browser on its next visit; derive erasure fields from the same versioned registry every integration writes through. Verification matrix extended to 10 cases.

### Updated — `woocommerce/wc-order-lifecycle-and-items`

New section **"Model paid business events separately from page and status events"**: `woocommerce_thankyou` proves a receipt page rendered, not that payment captured; `woocommerce_new_order` isn't a stable Purchase event. For a paid conversion, key off `woocommerce_payment_complete` / `woocommerce_order_payment_status_changed`, load the order fresh and verify `is_paid()`, claim a durable versioned event (`order:{id}:purchase:v1`) before enqueueing remote work, and pass the same key as a provider idempotency field. A unique insert / `INSERT IGNORE` only dedupes if the downstream action fires **only when this invocation created the row** — firing `do_action()`/a remote call after a no-op insert bypasses dedup. Refunds/cancellations/renewals are separate versioned events, not replays of the initial Purchase.

Domain + root README rows and the skill counter (200 → 202) updated; `skills-index.json` regenerated. Plugin count unchanged (both new skills are WordPress core).

## 2026-07-14 (dev-tooling: local Docker environments)

### Added — `dev-tooling/wp-env-local-dev` and `dev-tooling/wp-docker-compose-stack`

Two skills for local WordPress Docker environments, **grounded by actually booting and verifying every claim** on Docker 29.3 / Compose v5.1 (not from docs alone):

- **`wp-env-local-dev`** — the official `@wordpress/env` wrapper (11.10.0) as the *default* for plugin/block development: the verified trap that bare `npx wp-env` installs an unrelated stub npm package (`wp-env@1.0.1`); `.wp-env.json` anatomy with `core: null` confirmed to install the latest production WP (7.0.1) and `phpVersion: "8.3"` honored; `plugins: ["."]` mapping verified active with live hooks on the frontend; the twin dev (8888) / tests (8889) instances; `run cli` / `tests-cli`; the tests container's preinstalled PHPUnit + Composer + `WP_TESTS_DIR=/wordpress-phpunit`; `--xdebug` (Xdebug 3.5.3 confirmed loaded).
- **`wp-docker-compose-stack`** — the escape hatch when wp-env's abstraction runs out, built around the empirically-hit gotchas: the official image resolves `WORDPRESS_*` config from env **at request time** (`wp-config.php` `getenv` + `eval` of `WORDPRESS_CONFIG_EXTRA`), so a wp-cli container without the same env silently runs on defaults — our `wp redis enable` failed against 127.0.0.1 exactly this way → shared YAML-anchor env block; mariadb `healthcheck.sh` + `service_healthy` gating; `wordpress:latest` lags releases (shipped WP 6.8.3 / PHP 8.3 while wp-env installed 7.0.1) → pin tags; wp-cli as `user: "33:33"` (verified `www-data` ownership of written files; alpine cli defaults to uid 82); Redis drop-in end-to-end (`Status: Connected`, Predis 2.4.0 fallback — no phpredis in the official image; pecl Dockerfile for phpredis verified); `wp_mail` failing on the invalid `wordpress@localhost` From *before any SMTP attempt* + the `phpmailer_init`/`wp_mail_from` Mailpit fix (delivery verified via the Mailpit API); `uploads.ini` conf.d mount; Xdebug 3.5.3 pecl build. Ships the boot-verified files under `examples/` (compose stack, uploads.ini, Xdebug Dockerfile, Mailpit mu-plugin).

Positioning is deliberate: wp-env is the recommended default, the compose stack is for when custom services (Redis, Mailpit, phpredis, nginx) are needed; node build tooling (Tailwind, @wordpress/scripts) stays on the host. Domain + root README rows, skill counter (198 → 200), and `skills-index.json` updated.

## 2026-07-14 (dev-tooling: Strauss dependency prefixing)

### Added — `dev-tooling/wp-strauss-namespace-prefixing`

New skill for **Strauss** (`brianhenryie/strauss`, the maintained Mozart successor) — prefixing bundled Composer runtime dependencies so two plugins shipping different versions of the same library (Guzzle, Monolog, SDKs) stop colliding in the shared PHP process. Grounded against the upstream README and `composer.json` at **v0.28.1 (2026-07-11)**:

- The upstream-recommended **pinned `strauss.phar` via composer scripts** install (`prefix-namespaces` on `post-install-cmd` / `post-update-cmd`, `strauss include-autoloader` on `post-autoload-dump`) and why `composer require --dev` is discouraged (Strauss's own dependency tree — `composer/composer`, `symfony/console`, `nikic/php-parser` — would land in your dev autoloader).
- The `extra.strauss` config with verified defaults: `target_directory` (`vendor-prefixed`), inferred `namespace_prefix` / `classmap_prefix`, `constant_prefix` (empty = constants untouched), `packages` (defaults to all of `require` — dev tools never prefixed), `update_call_sites` (true/false/paths array), `delete_vendor_packages` + the dev-only `autoload_aliases.php` caveat, `override_autoload`, the three `exclude_*` blocks, `namespace_replacement_patterns`, `include_root_autoload`.
- Autoloader wiring (direct `vendor-prefixed/autoload.php` require vs `include-autoloader`), release/CI workflow (`--dry-run`, pin the phar release, never ship an unprefixed duplicate), the two things a mechanical rewrite can't decide — string class references and plugin-boundary type-hints (PSR interop) — plus Mozart migration (Strauss reads the Mozart config) and a short PHP-Scoper positioning note.

Domain README intro + table row, root README domain row, and the skill counter (197 → 198) updated; `skills-index.json` regenerated.

## 2026-07-14 (rules refresh)

### Updated — `rules/` layer aligned with the recent batches

Post-migration review of the always-on rules layer. The rules' own frontmatter (`scope` / `globs` / `always-apply`) is intentionally NOT the Agent Skills SKILL.md schema — it maps 1:1 onto tool-specific rule formats — and `rules/README.md` now states this explicitly so nobody "migrates" it by mistake. Content-wise every existing invariant was re-checked against the current groundings (WC 10.9.4 / WP 7.0) and all 12 defer-pointers still resolve; two small refreshes landed:

- **`woocommerce-baseline` 1.1.0** — new "Background work" invariants from the Action Scheduler delivery-semantics batch (never run slow work inline in checkout/order/webhook hooks — queue with Action Scheduler, scalar IDs only; callbacks must be replay-safe, no exactly-once guarantee), plus two defer-pointers: `wc-action-scheduler-jobs`, `wc-logging`.
- **`wp-core-baseline` 1.1.0** — REST bullet extended with the wp-rest-api rewrite's key false-positive guard: an `X-WP-Nonce` is CSRF protection, not authorization; capability checks still apply.

## 2026-07-13 (fifth batch — migration to the open Agent Skills format)

### Changed — every SKILL.md migrated to the portable Agent Skills specification

All **197 skills** re-shaped to the open [Agent Skills specification](https://agentskills.io/specification) so the collection is client-portable (Claude, Codex, any Agent Skills-compatible runtime). Bodies were preserved byte-for-byte except for the References merge described below.

- **Top-level frontmatter reduced to the standard fields** (`name`, `description`, `license`, `compatibility`, `metadata`, `allowed-tools`). The collection's custom scalars moved under `metadata` as namespaced string pairs: `author` → `wp-skills-author`, `contact` → `wp-skills-contact`, `plugin` → `wp-skills-plugin`, `plugin-version-tested` → `wp-skills-plugin-version-tested`, `wp-version-tested` → `wp-skills-wp-version-tested`, `php-min` → `wp-skills-php-min`, `api-stable-since` → `wp-skills-api-stable-since`, `last-updated` → `wp-skills-last-updated`, plus the two domain-specific scalars `woocommerce-version-tested` and `wpml-string-translation-version-tested` under the same namespace. All values quoted strings, per the spec's string→string metadata contract. The 11 existing `license` values stayed top-level (standard field).
- **`docs:` and `source-refs:` lists moved into the body `## References` section** (the portable metadata map cannot hold lists): merged into the 110 existing References sections without duplicating URLs/paths already cited (95 skills needed additions), appended as a new section elsewhere (75 skills). URL-shaped source-refs became `Related documentation` links; 10 better-route skills carried `docs` as a plain string rather than a list — normalized and preserved.
- **14 descriptions edited for spec compliance** — 6 exceeded the hard 1024-char limit (trimmed with trigger tokens preserved: `bd-better-route-bridge`, `bd-data-object`, `je-listings-callback`, `jfb-action-events`, `lw-site-manager-extend-abilities`, `wp-rocket-cache-invalidation`) and 8 more contained XML/HTML-tag-like `<...>` sequences, which Agent Skills clients embed in XML prompt blocks (rewritten without angle brackets: `bd-source-adapter`, `fluentcrm-rest-options`, `classic-theme-media-images`, `wc-product-search-select`, `wp-admin-settings-api`, `wp-cli-extending`, `wpml-config`, `wpml-string-translation`). PHP `->` / `=>` arrows were deliberately left in place — they are not tag-like and are load-bearing trigger tokens.
- **Emoji cleanup in 12 pre-existing bodies** surfaced by the new full-repo validation: red-circle antipattern markers replaced with the repo's `WRONG:` convention, the bidirectional-arrow glyph with ASCII `<->` (jet-engine x3, better-data x7, `lw-site-manager-extend-abilities`, `jfb-form-action`).

### Validation

- Official reference validator: **`skills-ref validate` passes on all 197 skill directories** (agentskills/agentskills reference implementation; on Windows requires `PYTHONUTF8=1` because the tool reads files with the locale encoding).
- Repo validator rewritten for the new schema and now also runs locally over the whole collection: `node .github/scripts/validate-skill.js --all` — passes with 0 errors.
- A migration audit compared every file against the previous commit: all legacy field values, docs URLs, and source paths verified present post-migration; no body content changed outside the References merge and the emoji cleanup.
- Documented exceptions to the spec's 500-line SKILL.md recommendation (pre-existing long bodies, not restructured during a schema migration): `jet-engine/je-dynamic-visibility-condition` (533), `jet-engine/je-query-builder-custom-type` (731), `jetformbuilder/jfb-form-action` (601).

### Repo / docs / tooling (open-format batch)

- `.github/scripts/validate-skill.js` — enforces the standard top-level field set, name charset/reserved-word rules, the 1024-char description hard limit, the no-tag-like-sequence rule, string-only `wp-skills-*` metadata, `compatibility` ≤500 chars, string `allowed-tools`; new `--all` mode validates the entire collection locally; >500-line warning aligned to the spec.
- `.github/scripts/build-skills-index.js` — reads the new frontmatter shape and flattens `metadata` into the index with the `wp-skills-` prefix stripped, so `skills-index.json` consumers keep seeing the pre-migration keys (`author`, `plugin`, `plugin-version-tested`, ...). `docs`/`source-refs` are no longer in the index metadata (they live in the SKILL.md body, which index consumers fetch anyway).
- `.github/scripts/build-skill-pr.js` (Submit-a-skill bot) — generates the new frontmatter shape, routes form-supplied docs URLs into the body References section, and rejects tag-like sequences in descriptions.
- `SKILL_TEMPLATE.md` and `CONTRIBUTING.md` rewritten for the new schema (standard fields only, the `metadata` string→string rule, the `wp-skills-*` namespace, docs/source-refs in body References, the official `skills-ref validate` command). `README.md` now presents the collection as portable Agent Skills with a spec link.
- `skills-index.json` regenerated.

## 2026-07-13 (fourth batch — Action Scheduler delivery semantics)

### Updated — `woocommerce/wc-action-scheduler-jobs` (major expansion)

The skill grew from an API-map-plus-gotchas card into a full delivery-semantics playbook (+153 lines), still grounded to WC 10.9.4 (which pins Action Scheduler **3.9.3** exactly — verified against the `10.9.4` tag's `composer.json`):

- **Delivery contract** — new section: `as_enqueue_async_action()` makes an action *due*, it does not *run* it; no exactly-once, strict FIFO, or max-start-time promises; run production-critical queues from a real system cron and monitor queue age.
- **Idempotency upgraded** — the order-sync example now derives a deterministic remote operation key (`Idempotency-Key`) instead of treating a post-success local meta marker as the idempotency boundary; explicit crash-window / replay discussion (outbox, reconciliation).
- **Recurring repair via the AS 3.9.3 ensure hook** — bootstrap-state option on activation + `action_scheduler_ensure_recurring_actions` (fired by AS's own daily internal action) behind an `as_supports( 'ensure_recurring_actions_hook' )` guard, with an idempotent fallback for older bundled copies; plus the consistently-failing recurring pause (filterable threshold, default 5 same-hook actions).
- **Explicit retries + telemetry** — new section: bounded attempt-carrying retries with exponential backoff and jitter, rethrow-after-scheduling so the failed attempt stays visible, and an `action_scheduler_failed_execution` (3 args) logging listener.
- **Args semantics** — args persisted as JSON (key order and scalar types affect exact-match queries; oversized args rejected by `validate_action()`), and callbacks invoked with `array_values( $args )` — associative keys are not PHP named arguments.
- **Groups vs locks** — new section: a group is an operational namespace, not a mutex / FIFO / per-resource serializer; owned atomic claims for overlap-sensitive work.
- **CLI diagnostics** — the 3.9.1+ system commands (`wp action-scheduler version [--all]` / `source [--all]` / `data-store` / `runner` / `status`, plus `action run`), the `--force` overlap warning, and the caveat that `source --all` omits duplicate physical copies registered under the same version.
- Common-mistakes list roughly doubled to match; frontmatter `last-updated` bumped and three source-refs added (`System_Command.php`, `ActionScheduler_Abstract_QueueRunner.php`, `ActionScheduler_RecurringActionScheduler.php`).

### Intake notes (Action Scheduler batch)

- Pre-check clean: no emoji, no tabs, YAML parses, no private-infra references.
- Every new API claim was source-verified against the `3.9.3` tag of `woocommerce/action-scheduler` (the wp-skills index gap for Woo's bundled AS procedural functions made web grounding necessary): `as_supports()` is real (`@since 3.9.3`, sole flag `ensure_recurring_actions_hook`), the ensure hook fires via a daily internal recurring action, `action_scheduler_failed_execution` passes `( $action_id, Exception, $context )` (Throwables are converted — the example's `Throwable` hint still binds), System_Command registers at the top-level `action-scheduler` namespace (so the skill's command names are correct), and the failure threshold defaults to 5.
- Noted for a future re-ground: **Action Scheduler 4.0.0 (2026-06-16) makes `$unique` args-aware as a breaking change** — the skill's central `$unique = hook + group` misconception holds for WC 10.9.4/AS 3.9.3 but must flip when Woo bundles AS 4.x; the skill's new "treat `$unique` as active-store-specific" warning already anticipates this.

### Repo / docs (Action Scheduler batch)

- `woocommerce/README.md`: `wc-action-scheduler-jobs` row rewritten to the new scope (also fixed its stale "WC 10.8" reference — the skill has been at 10.9.4 since the re-ground).
- Skill/plugin counts unchanged (content fix, no new skill).
- `skills-index.json` regenerated (description/hash/line-count refresh).

## 2026-07-13 (third batch — better-route 1.1)

### Updated — the entire `better-route/` domain re-grounded to 1.1.0

All 22 existing skills re-grounded against **better-route 1.1.0** (the 1.0 batch had left 10 at older baselines — the whole domain is now uniformly at `plugin-version-tested: "1.1.0"`), plus 4 refreshed `agents/openai.yaml` files. Headline consumer-visible 1.1 changes captured across the skills:

- **Fail-closed routing everywhere** — omitted access intent now denies `GET` and `OPTIONS` too, not only writes; every raw route must declare `permission()`, `protectedByMiddleware()`, or `publicRoute()`. Registration outside `rest_api_init` (or a `false` from WordPress) throws.
- **Identity & keys** — cache/idempotency/rate-limit keys default to the native logged-in WP user even without auth middleware; keys/fingerprints are structured and recursively canonicalized (old delimiter-concatenated strings gone). `TransientRateLimiter` now serializes read/modify/write under a MySQL named lock; `Retry-After` accompanies `X-RateLimit-*` on 429s.
- **Atomic idempotency schema migration** — re-run `WpdbAtomicIdempotencyStore::installSchema()` on deploy (adds `reservation_token`, migrates in place); `releaseOnThrowable` defaults to `false`; responses stored data-only.
- **Resource DSL strictness** — `allow([])` = no routes vs omitted = full CRUD, unsupported action names throw, `sourceCpt()` + `sourceTable()` on one Resource rejected, CPT reads fail closed on visibility, validation runs on final registration state, stable primary-key tie-break ordering, strict list parsers admit the WP global `_locale`/`_fields`/`_embed`/`_envelope`/`_jsonp` params.
- **CORS / ETag / errors** — the WP bridge handles preflight before dispatch and replaces core CORS headers on matched routes; ETag matching supports weak validators, lists, and `*`; `ApiException(..., headers: [...])` with CR/LF-validated values; only the allowlisted core validation `params` map reaches client details; audit/metric sink failures no longer mask responses.
- **JWT/JWKS** — configured `maxLifetimeSeconds` requires both `iat` and `exp`; JWKS over `wp_safe_remote_get()` HTTPS only; unknown-`kid` refreshes throttled with last-known-good fallback.
- **Woo routes** — registrar installs/migrates the shared atomic idempotency schema (no silent in-memory fallback), strict payload types with unknown nested-key rejection, order writes in a Woo transaction, coupon-code uniqueness under a named lock, `per_page > maxPerPage` is a 400 (not clamped).

### New skill — `better-route/br-optimistic-locking`

- **`better-route/br-optimistic-locking`** — Optimistic locking for REST writes with `If-Match` or version parameters and an atomic per-resource critical section (`OptimisticLockMiddleware`, `CallbackOptimisticLockVersionResolver`, `WpdbOptimisticLockCriticalSection`) — preventing stale updates, lost writes, and two cooperating writers passing the same version check concurrently (MySQL advisory lock; external writers need the same protocol or storage-level conditional updates). `plugin: better-route`, `plugin-version-tested: "1.1.0"`, `php-min: "8.1"`.

### Intake notes (better-route 1.1 batch)

- The drop arrived with a NEW frontmatter shape — `author`/`plugin`/`plugin-version-tested`/`php-min`/etc. nested under a `metadata:` block. The repo's validator contract (and all other domains) require these top-level, so all 23 SKILL.md frontmatters were flattened back to the repo shape on intake; content untouched.
- Otherwise clean: no emoji, YAML parses, no private-infra references.

### Repo / docs (better-route 1.1 batch)

- `better-route/README.md`: rewritten from the drop — 1.1.0 header (fail-closed default called out), skills re-grouped into sectioned tables (Core and migration / Resources / Authentication and network controls / Write and concurrency safety / HTTP behavior and public clients / Documentation, integrations, and support), `br-optimistic-locking` row added.
- Root `README.md` coverage line: **196 → 197 skills** (plugins unchanged at 29).
- `skills-index.json` regenerated (`skill_count` 196 → 197).

## 2026-07-13 (second batch — api-fetch)

### New skill — `wordpress/wp-api-fetch-client`

- **`wordpress/wp-api-fetch-client`** — Implement and audit browser-side WordPress REST clients with the bundled `wp-api-fetch` script handle, `wp.apiFetch`, and `@wordpress/api-fetch`: runtime identification (WordPress-configured global vs externalized npm import vs privately bundled copy), PHP enqueue dependencies, `path`/`url`/`data`/`body`/`parse`/`signal` option contracts, cookie auth + `X-WP-Nonce` (nonce is CSRF protection, not authorization), parsed REST error shapes vs `AbortError` / `fetch_error` / `invalid_json`, `parse: false` for headers and `X-WP-Total` pagination, `AbortController` cancellation and stale-response races, write-retry ambiguity, page-global middleware side effects (`X-HTTP-Method-Override` transport, the `per_page=-1` fetch-all trap, locale and nonce-refresh middleware), media uploads, and request mocks. Ships `reference.md` + `agents/openai.yaml`. `plugin: wordpress`, `plugin-version-tested: "7.0.1"`, `php-min: "7.4"`.

### Updated — `wordpress/wp-rest-api` rewritten (+ new `reference.md`)

- Re-grounded against core source (`rest-api.php`, `class-wp-rest-server.php`, `class-wp-rest-request.php`, `class-wp-rest-controller.php`) and rewritten in the false-positive-guard style: explicit core execution order (auth → route match → validate/sanitize → `permission_callback` → `callback`), review workflow with route matrix and identifier tracing, request-source precedence, `WP_REST_Controller` guidance, bounded pagination, explicit output shaping, cookie-auth notes covering the `wp-api-fetch` nonce middleware, and a new "False-positive guards" section (`__return_true` needs proof of intended privacy, nonce ≠ capability, validation-before-permission is not an auth bypass, core 401 vs 403 semantics). Split per progressive disclosure: `SKILL.md` + new `reference.md` (dispatch/auth debugging, controllers, collections, `register_rest_field()`). Scope boundary sharpened — inbound routes only; outbound `wp_remote_*` stays in `wp-http-api-client`, browser calls in the new `wp-api-fetch-client`.

### Fixed — validator/PR scripts missed the new `rankmath` domain

- `rankmath` added to the hardcoded `ALLOWED_DOMAINS` lists in `.github/scripts/validate-skill.js` and `.github/scripts/build-skill-pr.js` — the morning batch created the domain folder without registering it, so any PR touching `rankmath/**` would have failed the path-scope check with "changes outside permitted paths".

### Repo / docs (api-fetch batch)

- `wordpress/README.md`: `wp-rest-api` row rewritten; `wp-api-fetch-client` row added.
- Root `README.md` coverage line: **195 → 196 skills** (plugins unchanged at 29 — the new skill is `plugin: wordpress`).
- `skills-index.json` regenerated (`skill_count` 195 → 196).

## 2026-07-13

### New domain — Rank Math SEO (`rankmath/`)

Three compatibility skills for [Rank Math SEO](https://rankmath.com), all grounded against the free plugin source (`plugin: seo-by-rank-math`, `plugin-version-tested: "1.0.273"`, `wp-version-tested: "7.0.1"`, `php-min: "7.4"`), each shipping an `agents/openai.yaml` interface file:

- **`rankmath/rankmath-plugin-compatibility`** — Base compatibility layer: safe bootstrap around `rank_math/loaded` (fires during plugin file load, before `plugins_loaded:14` init and `after_setup_theme:2` module load), CPT/taxonomy discoverability, the narrowest frontend metadata filters (`rank_math/frontend/title` / `/description` / `/robots` associative array / `/canonical`, `rank_math/opengraph/*`), replacement variables via `rank_math_register_var_replacement()`, content-analysis integration via the `rank_math_content` JS filter, metadata persistence rules, and headless `getHead` support. Source-verified notes: the Schema module ID is `rich-snippet` (not `schema`), and the documented `rank_math_title` JS filter was not verifiable in the distributed 1.0.273 build.
- **`rankmath/rankmath-schema-integration`** — Extend the single JSON-LD `@graph` instead of printing a competing script: `rank_math/json_ld` at priority 100 (entity connector at 99), type-specific entity hooks, breadcrumb control, graph-integrity rules (no `array_values()` — later callbacks rely on associative keys; stored-schema keys derive from `meta_id`; `@type` may be an array; stable canonical-derived `@id`s), persistence traps around `rank_math_schema_*` postmeta, and security/privacy boundaries.
- **`rankmath/rankmath-sitemap-integration`** — XML sitemap inclusion: built-in providers first, entry/URL/exclusion filters, symmetric `get_posts`/`post_count` join+where SQL contracts (one-sided filtering yields sparse or truncated pages), custom provider design (`handles_type` / `get_index_links` / `get_sitemap_links`, one-based paging, stable ordering tiebreaker, no `implements` of the Rank Math interface in always-loaded files), and cache invalidation via the Cache Watcher, `rank_math/sitemap/invalidate_object_type`, or guarded `Cache::invalidate_storage()`. Documents the misspelled `rank_math/sitemap/exlude_posts_with_canonical_urls` hook as a narrow compatibility filter, not a general API.

### Updated

- `better-route/README.md`: `br-install-and-migrate` row caught up with the skill body — better-route is on Packagist since 1.0.0 (plain `composer require`), the "Composer VCS repo, NOT yet on Packagist" wording was stale.

### Intake notes

- Emoji cleanup, completing the 2026-07-12 pass (which only covered better-route): 7 leftover markers dating from earlier commits replaced with ASCII doc-signals — 5 `// 🔴` in `better-data/bd-security` (now `// INSECURE —` / `// BUG —`), 1 `// 💥` in `plugin-scaffold/wp-plugin-hooks` (now `// BUG — breaks existing listeners`), 1 `// 🔥 disaster` in `plugin-scaffold/wp-plugin-rewrite-rules` (now `// disaster`). `validate-skill.js` is back to 0 errors repo-wide.
- The rankmath batch itself validated clean on arrival: no emoji, YAML frontmatter parses (including the `agents/openai.yaml` files), no private-infra references, and all cross-references (`wp-security-audit`, `wp-metadata-api`, `wp-database-performance-audit`) resolve.
- The two parent-folder drops left over from 2026-07-12 (`plugin-scaffold/`, `wordpress/`) remain stale copies — the only diff is the known intentional `wp-html-api` ASCII-escape divergence; no action.

### Repo / docs

- New `rankmath/README.md` domain README with the three skill rows.
- Root `README.md`: `rankmath/` row added to the domain table; coverage line **192 → 195 skills**, **28 → 29 plugins** (`seo-by-rank-math` is a new distinct plugin).
- `skills-index.json` regenerated (`skill_count` 192 → 195; `domain_count` 19 → 20).

## 2026-07-12

### Updated — better-route re-grounded to v1.0.0 (first stable release)

- 12 `better-route/` skills re-grounded against **better-route 1.0.0**: `br-install-and-migrate` (new v1.0.0 behavior-change checklist), `br-auth-middleware` (`WpClaimsUserMapper` email/login mapping off by default + `email_verified` requirement; granted-scope `*` wildcards opt-in via `allowGrantedScopeWildcards`), `br-error-contract` (non-`ApiException` 400s no longer leak `details.exception`; new `insufficient_scope` / `coupon_exists` / `woo_line_items_locked` / `precondition_required` codes; `hpos_required` moved 409 → 503), `br-network-security` (`X-Forwarded-For` walked right-to-left to the closest untrusted hop — spoof-resistant), `br-cors-public-client` (`CorsPolicy` throws on `*` + `allowCredentials`), `br-hmac-signature` (query string unsigned by default; opt-in `signQueryString: true` fifth canonical line), `br-jwks-jwt-auth` (JWKS fetch via `wp_safe_remote_get`, bounded redirects/size), `br-single-use-token` (`WpCacheSingleUseTokenStore` throws without persistent object cache; documented `wp_salt('auth')` salt derivation), `br-idempotency` + `br-atomic-idempotency` (wpdb stores restrict `unserialize()` to the `Response` class), `br-openapi` (Woo monetary component fields typed `string`), and `br-woo-routes` (money as decimal strings, HPOS gate order-routes-only, working `?search=`, product `price` read-only, line-item edits locked on stock-reduced orders, `coupon_exists`, `HposGuard::declareCompatibility()` helper, customer delete fix, `orders_count`/`total_spent` off the default list fields).
- Intake consistency pass: `br-hmac-signature` and `br-jwks-jwt-auth` frontmatter descriptions still said "0.6.0" after the 1.0.0 bump, and `br-atomic-idempotency` / `br-cors-public-client` (minimal frontmatter, no version fields) still said "0.5.0" — all four descriptions now say 1.0.0.
- Not yet re-grounded (still at their older `plugin-version-tested` baselines): `br-routes`, `br-resource-cpt`, `br-resource-table`, `br-resource-policy`, `br-write-schema`, `br-etag-cache`, `br-rate-limiting`, `br-crypto`, `br-audit-enrichment`, `br-owned-resource-guards`.

### New skills — WordPress core audits + Metadata API

- **`wordpress/wp-batch-mutation-audit`** — Audits destructive or long-running batch writes for retry safety, idempotency, lost-response ambiguity, durable cursors, OFFSET drift, concurrent execution, atomic locks, partial failures, return-value handling, cancellation, and resumability. For AJAX loops, admin bulk tools, WP-Cron/Action Scheduler workers, WP-CLI migrations, importers, and backfills. `plugin: wordpress`, `plugin-version-tested: "6.0 - 7.0.1"`, `php-min: "7.4"`.
- **`wordpress/wp-database-performance-audit`** — Audits WordPress PHP data access for slow or unbounded SQL, LIMIT/OFFSET degradation, N+1 queries, missing cache priming, expensive postmeta joins, LONGTEXT sorting, leading-wildcard LIKE, unsuitable indexes, cache stampedes, stale invalidation, and direct-write cache bypass. `plugin: wordpress`, `plugin-version-tested: "6.0 - 7.0.1"`, `php-min: "7.4"`.
- **`wordpress/wp-metadata-api`** — Implements and audits post/user/term/comment/generic metadata code: per-API slashing contracts, revision redirection in post wrappers, multi-row keys and by-mid operations, return-value ambiguity, scalar typing, registration/auth schemas, and safe handling of serialized or double-serialized values (byte-length corruption, `is_serialized()` limits, object-construction trust boundaries). `plugin: wordpress`, `plugin-version-tested: "6.0 - 7.0.1"`, `php-min: "7.4"`.
- All three ship an `agents/openai.yaml` interface file like the other recent wordpress-domain skills.

### Updated — wordpress + plugin-scaffold false-positive-guard pass

A coordinated refinement wave against cargo-cult review findings, cross-referencing the new audit skills:

- **`wordpress/wp-security-audit`** (+ `reference.md`) — input pipeline reframed as "unslash → normalize when needed → validate"; new exact-preservation pattern for migration/import/opaque-meta tools (sanitizers are lossy — require type/size/encoding contracts and safe sinks instead of ritual `sanitize_text_field()`); new "False-positive guards" section (trust boundaries for nonces, code-generated `IN` placeholders); scope hand-offs to `wp-batch-mutation-audit` and `wp-metadata-api`.
- **`wordpress/wp-security-deep`** — object-injection severity now requires tracing who can write the raw serialized bytes and which gadgets are loadable; `allowed_classes => false` limits documented (doesn't bound graphs/recursion); transient locks demoted to "soft stampede hint"; cross-reference to `wp-batch-mutation-audit`.
- **`wordpress/wp-settings-storage-audit`** — custom admin form handlers are valid with equivalent controls (nonce, capability, field allowlist, schema validation, deliberate merge); `register_setting()` required for `options.php` / `/wp/v2/settings` integration, not as a universal precondition; separate scalar options accepted when write cadence/autoload/secret/migration needs differ; author-name diacritics fixed (Soczó Kristóf).
- **`wordpress/wp-query-cache`** — trigger boundary sharpened: core query-cache groups/salts only; general SQL, transient, OFFSET, and N+1 concerns routed to `wp-database-performance-audit`.
- **`plugin-scaffold/wp-plugin-options-storage`** — "ONE option, not 100" softened to "group coherent settings; separate independent state" — separate scalar options are valid for independent write cadence/autoload/capability/secret/migration needs; counter caveat expanded (a separate option limits the collision domain but is not an atomic increment).
- **`plugin-scaffold/wp-plugin-update-migrations`** — migration lock renamed to `MYPLUGIN_SOFT_LOCK_TRANSIENT` and documented as stampede reduction only (get-then-set is not atomic; `add_option()` is not a compare-and-set gate on current core — it uses `ON DUPLICATE KEY UPDATE`); correctness comes from idempotent steps + version-after-success; points long/destructive migrations at `wp-batch-mutation-audit`.

### Intake notes

- `wordpress/wp-html-api` was intentionally NOT re-synced this round — the incoming drop only replaced the repo's deliberate plain-ASCII `"\u{1F642}"` escape (and its explanatory comment) with a literal emoji glyph; the repo version was kept, matching the `wc-product-search-select` precedent from 2026-07-09/10.
- The rest of the two parent-folder drops (`plugin-scaffold/`, `wordpress/`) was byte-identical to the repo and needed no action.
- Validator cleanup (surfaced by `validate-skill.js` on the changed files): the four minimal-frontmatter better-route skills (`br-atomic-idempotency`, `br-cors-public-client`, `br-audit-enrichment`, `br-owned-resource-guards`) now carry the required `author` / `plugin` / `plugin-version-tested` / `php-min` fields — the first two at their re-grounded `"1.0.0"`, the untouched last two honestly at their original `"0.5.0"` baseline; and the 16 `// 🔴` annotation markers dating from the initial commit (across 8 better-route skills) were replaced with the ASCII `// WRONG:` marker to satisfy the emoji-free rule.

### Repo / docs

- `better-route/README.md`: header bumped to v1.0.0 (first stable) and the affected skill rows updated with the 1.0.0 behavior changes.
- `wordpress/README.md`: header widened; added `wp-batch-mutation-audit`, `wp-database-performance-audit`, and `wp-metadata-api` rows.
- `plugin-scaffold/README.md`: `wp-plugin-options-storage` and `wp-plugin-update-migrations` rows aligned with the refined guidance.
- Root `README.md` coverage line: **189 → 192 skills** (plugins unchanged at 28 — all three new skills are `plugin: wordpress`, excluded from the plugin count).
- `skills-index.json` regenerated (`skill_count` 189 → 192; `wordpress` 28 → 31; `domain_count` unchanged at 19).

## 2026-07-10

### New skills — WooCommerce Subscriptions REST + Stripe subscriptions/webhooks

- **`woocommerce/wcs-rest-api`** — Integrate with the WooCommerce Subscriptions REST API v3: subscription CRUD, `status` vs `transition_status`, GMT schedule fields, `payment_details` validation, related-order / order-to-subscriptions routes, notes, batch operations, creating subscriptions from an order, HPOS-safe behavior, APFS plan-route boundaries, authentication, idempotency, and the Store API separation. `plugin: woocommerce-subscriptions`, `plugin-version-tested: "9.0.0"`, `php-min: "7.4"`.
- **`woocommerce/wc-stripe-subscriptions`** — Integrate the WooCommerce Stripe Gateway (10.8+) with WooCommerce Subscriptions (9.0): gateway feature support, automatic renewal charges, Stripe customer/payment-method metadata, failed-renewal recovery, SCA, change-payment `SetupIntent`s, update-all behavior, Express Checkout on the change-payment page, detached tokens, and safe test cases. `plugin: woocommerce-gateway-stripe + woocommerce-subscriptions`, `plugin-version-tested: "woocommerce-gateway-stripe 10.8.3; woocommerce-subscriptions 9.0.0"`, `php-min: "7.4"`.
- **`woocommerce/wc-stripe-webhooks`** — Build or audit integrations around WooCommerce Stripe Gateway webhooks and asynchronous payment settlement: the canonical `wc-api` endpoint, `Stripe-Signature` validation, order resolution, PaymentIntent / Checkout Session deferral, Action Scheduler, order locks, idempotency, safe extension hooks, Adaptive Pricing dependence, unexpected-charge detection, logging, and deprecated Stripe hooks/classes. `plugin: woocommerce-gateway-stripe`, `plugin-version-tested: "10.8.3"`, `php-min: "7.4"`.

### Updated — WooCommerce Subscriptions & Stripe skills

- **`woocommerce/wc-stripe-add-payment-method`** — re-grounded to WooCommerce Stripe Gateway **10.8.3** (from 10.6.1) and split into `SKILL.md` + a new `reference.md`.
- 6 `wcs-*` Subscriptions skills refreshed against **WooCommerce Subscriptions 9.0.0**: `wcs-data-model-switching-gifting` (+ new `switching-reference.md`), `wcs-health-check-processing`, `wcs-renewal-scheduler` (+ new `programmatic-renewal.md`), `wcs-subscription-downloads`, `wcs-subscription-hooks`, and `wcs-subscription-plans-apfs` (+ new `headless-admin-reference.md`).
- `wc-product-search-select` was intentionally NOT re-synced this round — the incoming drop only re-introduced the literal `✕` glyph, which the repo already carries as ASCII ("clear (x)"); the repo version was kept.

### Repo / docs (Subscriptions + Stripe batch)

- `woocommerce/README.md`: added a `wcs-rest-api` row (Subscriptions) and `wc-stripe-subscriptions` + `wc-stripe-webhooks` rows (extensions).
- Root `README.md` coverage line: **186 → 189 skills** (plugins unchanged at 28 — all three new skills reuse the existing `woocommerce-gateway-stripe` / `woocommerce-subscriptions` plugin values).
- `skills-index.json` regenerated (`skill_count` 186 → 189; `woocommerce` 32 → 35; `domain_count` unchanged at 19).

### New skill — WooCommerce core logging (`wc-logging`, WC 10.9.4)

- **`woocommerce/wc-logging`** — Add production-safe WooCommerce logging with `wc_get_logger()`. Covers stable log sources, severity levels and thresholds, structured `context`, correlation IDs, sensitive-data redaction, the DB vs file handler + retention model, volume control, custom handlers, and why logs are diagnostics not durable business state — for adding diagnostics to gateways, webhooks, background jobs, imports, REST endpoints, or order integrations. `plugin: woocommerce`, `plugin-version-tested: "10.9.4"`, `php-min: "7.4"`.

### Updated — WooCommerce core skills re-grounded to WooCommerce 10.9.4

- 19 `woocommerce/` core skills were re-verified and refreshed against **WooCommerce 10.9.4** (`plugin-version-tested` bumped from the prior `10.7` / `10.8.0` / `10.9.1` / `10.9.3` / `10.x` baselines): `wc-action-scheduler-jobs`, `wc-admin-inline-scripts`, `wc-cart-checkout-classic`, `wc-coupon-dynamic`, `wc-customer-and-sessions`, `wc-emails-classic`, `wc-hpos-compatibility`, `wc-order-lifecycle-and-items`, `wc-payment-gateway`, `wc-payment-tokens`, `wc-product-attribute-swatches`, `wc-product-search-select`, `wc-rest-api-v4`, `wc-shipping-method`, `wc-shipping-providers`, `wc-store-api`, `wc-variation-gallery`, `wc-variations-data`, `wc-variations-pricing-filters`.
- **`woocommerce/wc-rest-api-v4`** — split into `SKILL.md` + a new `reference.md` (progressive disclosure).
- **`woocommerce/wc-sequential-order-numbers-pro`** — content refreshed in the same pass (extension; `plugin-version-tested` unchanged at `1.21.9`).
- The WooCommerce extension-family skills were unchanged this batch — Subscriptions (`wcs-*`, 9.0.0), Memberships (`wcm-*`, 1.29.0), and the Stripe gateway (`wc-stripe-add-payment-method`, 10.6.1).
- Intake formatting fix: `wc-product-search-select` had a literal `✕` reintroduced in the data-attribute table; restored to the repo's ASCII wording ("a clear (x) control") to keep the source emoji-free.

### Repo / docs (WooCommerce batch)

- `woocommerce/README.md`: added a `wc-logging` row to the WooCommerce core table.
- Root `README.md` coverage line: **185 → 186 skills** (plugins unchanged at 28 — `wc-logging` is `plugin: woocommerce`, already counted).
- `skills-index.json` regenerated (`skill_count` 185 → 186; `woocommerce` 31 → 32; `domain_count` unchanged at 19).

### New skills — WordPress core security & privacy (WP 7.0.1)

- **`wordpress/wp-file-upload-security`** — Implement or audit secure WordPress file uploads and sideloads. Covers `media_handle_upload()`, `wp_handle_upload()`, `wp_check_filetype_and_ext()`, strict MIME/extension allowlists, capability + nonce checks, size limits, attachment cleanup, SVG/archive (ZIP) policy, remote-download cleanup, and private file storage — for code that handles `$_FILES`, multipart forms, REST uploads, Media Library attachments, imported remote files, or custom download endpoints. `plugin: wordpress`, `plugin-version-tested: "6.0 - 7.0.1"`, `php-min: "7.4"`.
- **`wordpress/wp-http-api-client`** — Implement or audit outbound HTTP integrations. Covers `wp_remote_request()` / `wp_safe_remote_get/post/request()`, bounded timeouts / redirects / response sizes, host allowlists (SSRF), JSON handling, auth-header redaction, retries + idempotency, streaming downloads, and test hooks — for plugins that call an external API, webhook destination, feed, license server, OAuth endpoint, remote file, or fetch a user-supplied URL. `plugin: wordpress`, `plugin-version-tested: "6.0 - 7.0.1"`, `php-min: "7.4"`.
- **`wordpress/wp-privacy-personal-data`** — Implement or audit WordPress privacy integration. Covers `wp_add_privacy_policy_content()`, personal-data exporters (`wp_privacy_personal_data_exporters`) and erasers (`wp_privacy_personal_data_erasers`), the paged callback contract, retained-data messages, idempotent erasure, custom tables/meta/remote systems, retention, and multisite scope — for plugins storing emails, IPs, user identifiers, profiles, form submissions, logs, orders, or other personal data. `plugin: wordpress`, `plugin-version-tested: "4.9.6 - 7.0.1"`, `php-min: "7.4"`.

### Updated — WordPress core skills re-grounded to WP 7.0.1

- The 25 existing `wordpress/` skills were re-verified and refreshed against **WordPress 7.0.1** (`plugin-version-tested` bumped from the prior `… - 7.0` / point releases; e.g. `wp-presence-api` presence-api-v0.1.2 → v0.1.4), with content and examples updated where the release moved ground.
- **`wordpress/wp-abilities-api`** — split into `SKILL.md` + a new `reference.md` (progressive disclosure).
- **`wordpress/wp-html-api`** — in the text-node mutation example, the literal `🙂` was replaced with the equivalent PHP `\u{1F642}` escape so the source stays emoji-free (repo emoji ban); runtime behavior is unchanged.

### Repo / docs (this batch)

- `wordpress/README.md`: intro now mentions file-upload / outbound-HTTP security and privacy tooling; added rows for the three new skills.
- Root `README.md` coverage line: **182 → 185 skills** (plugins unchanged at 28 — all three new skills are `plugin: wordpress` core).
- `skills-index.json` regenerated (`skill_count` 182 → 185; `wordpress` 25 → 28; `domain_count` unchanged at 19).

### Repo / docs

- Root `README.md` now shows a coverage line under the title — **182 skills · 28 plugins** (skill count + distinct plugins/products the skills cover, excluding WordPress core). Bump both numbers when skills/plugins are added.

### New skill — `elementor/elementor-experiments-and-markup` (Elementor 4.1.4 / Pro 4.1.2)

- **`elementor/elementor-experiments-and-markup`** — Design addons / widgets / dynamic tags to survive Elementor's two STABLE, default-ON "Performance" experiments that change rendered HTML. Covers runtime detection (`Plugin::$instance->experiments->is_feature_active()` — the effective default differs between fresh and upgraded installs, so never assume), **Optimized Markup** (`e_optimized_markup`, drops the `.elementor-widget-container` inner wrapper — your own widget keeps it because `Element_Base::has_widget_inner_wrapper()` defaults to `true`, but CSS/JS targeting core/Pro widgets' wrapper breaks; override the method with the core one-liner to opt in), **Inline Font Icons** (`e_font_icon_svg`, renders inline SVG and does not load Font Awesome CSS on the frontend — always emit icons via `Icons_Manager::render_icon()`, and note the editor still loads fonts so a hardcoded `<i>` looks fine there but breaks live), and registering your own experiment via `elementor/experiments/default-features-registered`. Grounded in verified 4.1.4 / 4.1.2 line refs. `plugin: elementor`, `plugin-version-tested: "4.1.4 (free) / 4.1.2 (pro)"`, `php-min: "7.4"`.

### Updated — Elementor & Szamlazz.hu skills re-grounded

- **`elementor/elementor-deprecations`** — re-verified against Elementor 4.1.4 / Pro 4.1.2 (from 4.0.7 / 4.0.4): the addon-facing deprecation surface is unchanged, the reference snapshot notes that explicitly, adds the Pro Forms `elementor_pro/forms/register_action` → `elementor_pro/forms/actions/register` rename, and corrects the call-site counting methodology (~77 real invocations once method definitions / comments are filtered out, vs the naive ~82) with `deprecated_hook` clarified as having no direct addon-facing call site.
- **`szamlazzhu/szamlazzhu-document-xml-compatibility`** — re-checked against WooCommerce 10.9.4: documents 6.2.2's built-in custom-order-number IPN mapping (Custom Order Numbers for WooCommerce, Sequential Order Numbers) via HPOS-safe `wc_get_orders()` and the `wc_szamlazz_ipn_request_parameters` hook, adds the `void_receipt` document type and more IPN hooks, the `si` (Slovenian) auto-detection-allowlist gap, and the gotcha that `WC_Szamlazz::$version` is still `6.2.1` (an asset version — don't use it for feature detection).
- **`szamlazzhu/szamlazzhu-vat-checkout-compatibility`** — re-checked against WooCommerce 10.9.4: adds the cart `vat_number` vs checkout `billing_vat_number` payload split (two different Store API surfaces), corrects the `wc_szamlazz_should_fail_eu_vat_validation` semantics (it defaults to failing invalid VIES results; VIES *outages* are converted to `valid => true` separately, so failing closed on outages needs `wc_szamlazz_vat_number_validation_results`), the validation-filter arg counts (2 for NAV, 3 for VIES), and the subscription-renewal meta nuance (document meta is excluded from renewals, VAT meta is not).

### Repo / docs (this batch)

- `elementor/README.md`: intro now mentions the markup experiments; new `elementor-experiments-and-markup` row.
- `szamlazzhu/README.md`: intro "Verified … on WooCommerce 10.8.1" → 10.9.4.
- `skills-index.json` regenerated (`skill_count` 181 → 182; `elementor` 4 → 5; `szamlazzhu` unchanged at 2; `domain_count` unchanged at 19).

### New skills

- **`fluentcrm/fluentcrm-companies-model`** — Work with FluentCRM 3.x Companies / B2B account records from a companion plugin. Covers guarding the experimental `company_module` flag (`Helper::isCompanyEnabled()`), `FluentCrmApi('companies')->createOrUpdate()` (lookup by id or exact name; `owner_id` is a Subscriber ID, not a WP user ID; `custom_values` formatted by `CustomCompanyField`), the `Company` / `fc_companies` model, the primary `company_id` vs the many-to-many pivot (`Company::subscribers()` / `Subscriber::companies()`), `attachContactsByIds` / `detachContactsByIds` with owner/primary reassignment on detach, the company hooks, and company-aware contact filters/segments. Corrects the `getCompany()` name-vs-email lookup trap. `plugin: fluent-crm`, `plugin-version-tested: "FluentCRM 3.1.8"`, `php-min: "7.4"`.
- **`fluentcrm/fluentcrm-event-tracking`** — Track and consume FluentCRM 3.x contact events. Covers guarding the experimental `event_tracking` flag (`track()` returns `WP_Error('not_enabled')` when off), `FluentCrmApi('event_tracker')->track()` and its subscriber-resolution order + required `event_key` / `title`, repeatable (counter-increment) vs append-only rows and why the counter is app-level not atomic, the `fluent_crm/track_event_activity` action bridge, the `fluent_crm/event_tracked` hook, the `event_tracking_*` advanced contact filters and `event_tracking_keys` option source, and FluentCampaign Pro's Tracking Event Recorded trigger / Add Event Tracking action. `plugin: fluent-crm`, `plugin-version-tested: "FluentCRM 3.1.8 + FluentCRM Pro 3.1.8"`, `php-min: "7.4"`.
- **`wp-rocket/wp-rocket-mcp-and-abilities`** — Expose, scope, or lock down WP Rocket settings for AI / MCP clients — new in WP Rocket 3.23. Frames the surface as two independent layers with opposite defaults: the WP Abilities API entries (`wp-rocket/get-options` readonly, `wp-rocket/set-option` destructive, cap `rocket_manage_options`) default ON (`rocket_enable_abilities`), while the MCP OAuth 2.1 server (`/wp-json/mcp/mcp-oauth-server`, `/oauth/*`, `/.well-known/*`, trusted publisher Claude) defaults OFF (`rocket_mcp_oauth_server_enabled`) — so turning the server off does not stop AI settings access; only `rocket_enable_abilities => false` does. Covers the additive `rocket_mcp_options_allowlist` (adding exposes, removing restricts), `rocket_mcp_trusted_publishers` (exact client_id + host SSRF gate), the typed `wpm_apply_filters_typed` filters, `set-option` update-vs-replace merge semantics, three-part feature detection (WP Rocket 3.23+, `wp_register_ability`, `McpAdapter`), and a security checklist. `plugin: wp-rocket`, `plugin-version-tested: "3.23"`, `php-min: "7.4"`.

### Updated — FluentCRM skills re-grounded against FluentCRM 3.1.8 (+ Pro 3.1.8)

The eight existing FluentCRM skills were re-verified against FluentCRM 3.1.8 / Pro 3.1.8 (from 2.9.87 / 3.1.5 / Pro 3.1.0 baselines) with corrected internals and refreshed `plugin-version-tested`. Notable:

- **`fluentcrm-funnel-trigger`** — trigger-registration timing model corrected for 3.1.8: active trigger listeners register on `init:2` when `fluentcrm_funnel_arg_num_{name}` is already present, else fall back on `init:20`; late registration can miss `init:10` events or multi-arg hooks (replacing the earlier `FunnelHandler::handle` on `fluentcrm_addons_loaded` framing).
- **`fluentcrm-overview`**, **`-funnel-action`**, **`-funnel-benchmark`**, **`-contact-models`**, **`-automation-sequence-models`**, **`-smartcodes-segments`**, **`-rest-options`** — refreshed model/hook details and examples for 3.1.8.
- Formatting cleanups applied during intake: removed the `↔` glyph from two tables (→ `<->`), and trimmed the `fluentcrm-funnel-action` description back under the 1024-char router budget (the edit had pushed it to 1115).

### Updated — WP Rocket cache skills

- **`wp-rocket-cache-invalidation`** and **`wp-rocket-cache-rejection-and-filters`** — refreshed, and cross-linked to the new `wp-rocket-mcp-and-abilities` skill. Formatting cleanup: replaced the `🔴` marker in WRONG-example code comments with a plain `WRONG:` text marker, and wrote the ability reference as `wp-rocket/set-option` (consistent with `wp-rocket/get-options`).

### Repo / docs

- `fluentcrm/README.md`: intro now lists companies + event tracking; two new skill rows; stale "Tested 3.1.5 / Pro 3.1.0" mentions bumped to 3.1.8.
- `wp-rocket/README.md`: new `wp-rocket-mcp-and-abilities` row.
- `skills-index.json` regenerated (`skill_count` 178 → 181; `fluentcrm` 8 → 10; `wp-rocket` 2 → 3; `domain_count` unchanged at 19 — both existing domains).

## 2026-07-09

### Updated — plugin-scaffold skills default to `src/` + Composer PSR-4 (WP 7.0)

Both plugin-structure skills were modernized to make **`src/` + Composer PSR-4 with PascalCase filenames** the default scaffold, and to treat legacy `includes/class-*.php` (WPCS-era procedural) as a migration target rather than a starting point. The two skills stay consistent with each other and cross-reference one another.

- **`plugin-scaffold/wp-plugin-bootstrap`** — `plugin-version-tested` `6.5 - 6.9` → `6.5 - 7.0`; autoloader example and `composer.json` now map `MyPlugin\` to `src/` (was `includes/`); the manual `spl_autoload_register` fallback reframed as an *optional scoped* release-ZIP safety net (not a second filename convention); added a baseline `src/` tree, a `composer dump-autoload -o` release step, a legacy-migration trigger, and WRONG/RIGHT examples contrasting `class-*.php` with PSR-4. Fixed a malformed inline-code span in the header-fields section (`` `get_plugin_data()` (`wp-admin/includes/plugin.php`) ``).
- **`plugin-scaffold/wp-plugin-architecture`** — `plugin-version-tested` `6.3 - 6.9` → `6.3 - 7.0`; folder-layout examples and rules moved from `includes/` to `src/`; added the Composer `psr-4` mapping snippet, an `includes/class-*.php` → `src/Domain/ClassName.php` migration rule, and matching WRONG/RIGHT examples.

Both `plugin-scaffold/README.md` rows updated to describe the `src/` default; `skills-index.json` regenerated (counts unchanged — existing-skill content updates only).

### New skill — `wordpress/wp-settings-storage-audit` (WP 7.0)

An audit / verdict skill for the settings-persistence contract, sitting above the three "how-to" settings skills (`wp-admin-settings-api`, `wp-plugin-options-storage`, `classic-theme-customizer`) the way `wp-i18n-audit` sits above the i18n implementation skills. The core question it answers: can another developer predict where each setting is stored, what shape it has, when it loads, how it is sanitized, and what reacts after it changes?

- **`wordpress/wp-settings-storage-audit`** — Audit how a WordPress plugin or classic theme stores settings and configuration, returning a Correct / Risky / Incorrect verdict plus a storage map, severity-tagged findings, fix plan, and migration notes. Walks the workflow: classify the setting to the right primitive (option / user·post·term meta / transient / site option / custom table / `theme_mod`), require a stable prefixed key and a documented array shape (option-as-schema, no anonymous JSON blobs), verify the Settings API save path (`register_setting` on `admin_init`, matching `settings_fields`/`do_settings_sections`, `myplugin_settings[key]` field names, tab-merge so missing tab keys aren't blanked), sanitize-as-schema (full clean shape, no side effects in `sanitize_callback` — use `update_option_{$option}`), decide autoload deliberately (WP 6.6+ `auto`/`auto-on`/`auto-off`/`on`/`off` internal model, `'yes'`/`'no'` deprecated since 6.7, `wp_set_option_autoload()` / `wp_set_option_autoload_values()`), expose REST settings only with a matching `show_in_rest` schema (array `items`, object `properties`, `manage_options`), audit Customizer `theme_mod` vs `option` and multidimensional IDs, and flag deprecated groups/handlers (`misc`/`privacy`, `add_option_update_handler()`, `$new_whitelist_options`, `blacklist_keys`). `plugin: wordpress`, `plugin-version-tested: "7.0"`, `php-min: "7.4"`.

### Updated — settings-storage skills refreshed against WP 7.0 and cross-linked to the new audit

Three existing settings skills got small, verified fixes and a cross-reference to `wp-settings-storage-audit`:

- **`wordpress/wp-admin-settings-api`** — description now names keyed field names, object/array `show_in_rest` schemas, and deprecated settings groups; added `source-refs`; added the "option array is a schema, not a bucket" note; documented that an array setting shown in REST requires `show_in_rest.schema.items` or `register_setting()` triggers `_doing_it_wrong()`; flagged unregistered-option posts and the `misc`/`privacy` deprecated groups.
- **`plugin-scaffold/wp-plugin-options-storage`** — `plugin-version-tested` `6.5 - 6.9` → `6.5 - 7.0`; added `source-refs`; **corrected `wp_set_option_autoload()` availability from "WP 6.7+" to "WP 6.4+"** (verified `since 6.4.0` via the hook/symbol index) and added the batch `wp_set_option_autoload_values()`.
- **`theme-development/classic-theme-customizer`** — added autoload guidance for `type => 'option'` Customizer settings (core defaults multidimensional option writes to autoload), a multidimensional-setting-ID note, and a new Cross-References section; fixed the selective-refresh `source-ref` path (`wp-includes/customize/…`).

### Repo / docs

- `wordpress/README.md`: new `wp-settings-storage-audit` row, grouped with the other audit skills.
- `skills-index.json` regenerated (`skill_count` 177 → 178; `wordpress` 24 → 25; `domain_count` unchanged at 19 — `wordpress` is an existing domain).
- The new skill ships an `agents/openai.yaml` interface descriptor.

### New plugin in `lw-plugins/` — LW Firewall (`lw-firewall` 1.3.2)

Three skills for the newest LW-family plugin, **LW Firewall** — an MU-plugin-worker firewall (rate limiting, IP allow/deny lists, geo/bot blocking, auto-ban, registration spam protection). As with every LW-family skill, these are for making **your own** plugin/endpoint/form/automation cooperate with LW Firewall — consuming its public API, never editing the plugin or the installed worker. The anchoring facts across the batch: the real protection runs from `wp-content/mu-plugins/lw-firewall-worker.php` on `muplugins_loaded` priority 1 (before normal plugins), the worker only detects a fixed set of request types (so arbitrary pretty URLs are not rate-limited unless they match), the honeypot + proof-of-render token are bound to the default WP registration form only (custom forms must opt in via the public `RegisterGuard` / `RegisterToken` API), and `LW_FIREWALL_*` `wp-config.php` constants win over saved options for single-value reads.

- **`lw-plugins/lw-firewall-rate-limit-worker`** — Make a plugin compatible with the MU-plugin worker: the fixed check order (kill switch → `enabled` → server/localhost skip → `ip_whitelist` → `ip_blacklist` → geo → auto-ban → 404 flood → bot UA → endpoint detection → rate limit), the detected request types (`cron`/`xmlrpc`/`login`/`rest`/`filter`), narrow `filter_params` substring rules with per-prefix limits, endpoint-local self-protection via `RateLimiter::is_allowed_key()` + `AutoBanner::record_violation()` + `lw_firewall_resolve_storage()` (with namespaced keys, never the worker's `login_*`/`rest_*`/`filter_*` keys), the `IpDetector::get_ip()` Cloudflare-range trust model, whitelist/blacklist CIDR handling, worker lifecycle (install/remove/version-mismatch bail/`LW_FIREWALL_DISABLE_WORKER`), and response codes. `plugin: lw-firewall`, `plugin-version-tested: "1.3.2"`, `php-min: "8.1"`.
- **`lw-plugins/lw-firewall-registration-guard`** — Wire a custom registration form into LW Firewall's spam protection. The plugin auto-protects only the core `register_form` / `registration_errors` (when `users_can_register`); custom/AJAX/REST/Woo/CRM/LMS signups opt in. Covers the token (`lw_fw_reg_token`) + honeypot (`lw_fw_url`) fields, the preferred server-rendered path (`RegisterGuard::render_fields()` + `RegisterGuard::validate( WP_Error )`), headless token issue (`RegisterToken::issue()`), manual validation (`RegisterToken::verify( $token, $min_fill_time, $max_age, $storage )`), single-use replay protection, generic error messaging (never leak which check failed), and reject-count auto-ban shared with the worker store — plus the reminder that the token is anti-spam, not a WordPress nonce. `plugin: lw-firewall`, `plugin-version-tested: "1.3.2"`, `php-min: "8.1"`.
- **`lw-plugins/lw-firewall-management-abilities`** — Automate or audit firewall management across its three surfaces: WP-CLI (`wp lw-firewall status|config|config-items|ip|worker`), LW Site Manager abilities (`lw-firewall/get-options`, `get-log`, `list-blocked`, `block-ip`, `unblock-ip`, all `can_manage_options`), and admin import/export. Covers the single-option model (`Options::get_all()` / `save()` merge-with-defaults, list-typed keys), constants winning over options, why abilities touch only the manual `ip_blacklist` (auto-bans stored separately), the capped `lw_firewall_log`, MU-worker status/reinstall, and safe config migration. `plugin: lw-firewall`, `plugin-version-tested: "1.3.2"`, `php-min: "8.1"`.

### New skill — `polylang/polylang-compatibility-audit` (Polylang 3.8.5 / Pro 3.8.5 / Woo 2.2.2)

The audit / verdict companion to the six Polylang implementation skills — the Polylang analogue of `wpml-compatibility-audit`. Where the others tell you *how* to make one surface compatible, this one tells you *what to inspect* across a whole plugin/theme and *how to classify* what breaks.

- **`polylang/polylang-compatibility-audit`** — Audit whether a plugin or classic theme is compatible with Polylang, Polylang Pro, and Polylang for WooCommerce end to end, and return a verdict (Compatible / Partially compatible / Not Polylang-compatible / Not testable) plus a severity-tagged findings-and-fix report. Walks each surface in order: stack detection (`POLYLANG_VERSION` / `POLYLANG_PRO` / `PLLWC_Data_Store`), static gettext vs admin-entered dynamic strings (`pll_register_string()` + `pll__()` / `PLL_Translate_Option`), stored object IDs & URLs needing `pll_get_post` / `pll_get_term` / `pll_home_url` (with the `0`-on-miss trap and the "don't concatenate `/$lang/`" rule), CPT/taxonomy opt-in and its timing, model-based creation/import/sync (`pll_insert_post` / `pll_save_post_translations` — never write the private language/translation taxonomies), queries & custom tables (Polylang does not language-filter custom SQL — needs a `lang` column or a documented snapshot), REST/AJAX/headless `lang` propagation, Pro-only assumptions guarded behind `POLYLANG_PRO` (translated/shared slugs, sync, ACF), WooCommerce data-store paths, and the highest-risk async output (cron, webhooks, PDFs, emails, exports, CLI) that must choose an explicit language. Includes verdicts, dynamic-string and stored-ID checklists, a common-findings severity table, and a report format; defers to the six implementation skills and `wp-i18n-audit` for the actual fixes. `plugin: polylang + polylang-pro + polylang-wc`, `plugin-version-tested: "Polylang 3.8.5 + Polylang Pro 3.8.5 + Polylang for WooCommerce 2.2.2"`, `php-min: "7.4"`.

### Updated — `lw-plugins/lw-elallas-integration` (Elállás for WooCommerce 1.0.11 → 1.0.12)

Re-grounded against Elállás for WooCommerce 1.0.12 with several new extension points and refreshed source line references (SKILL.md + reference.md).

- New `elallas_resolve_order_number` filter (`(int $order_id, string $number)`, return `0` to fall through) — the order the customer types is the **display** order number, resolved via this filter → WooCommerce Sequential Order Numbers Pro/free helpers → native ID fallback; compatibility code must never `absint()` the public form value. Cross-references the new `wc-sequential-order-numbers-pro` skill.
- `elallas_case_status_changed` is now **4-arg** (`…, string $message`) — the optional customer-visible admin note (empty for REST / LW Site Manager transitions); register `accepted_args` as `4` to read it.
- Documented product/category/tag withdrawal exceptions (`_lw_elallas_excluded` / `_lw_elallas_exclusion_reason`, seven reason keys) which flag case items as `eligibility_flag = 'excepted'` for manual review rather than hard-blocking.
- Rewrote the multilingual section around **runtime** WPML/Polylang translation of admin-entered strings and `Multilingual::object_id()` page resolution, with the intentionally narrow `wpml-config.xml` scope (do not double-register the option strings as WPML `<admin-texts>`).
- Added the PII-scrubbed WooCommerce logging surface (source `elallas-for-woo`) and the `elallas/get-audit-log` Site Manager ability; updated all verified line numbers to 1.0.12.

### Repo / docs

- `lw-plugins/README.md`: intro now lists LW Firewall; three new firewall skill rows; the `lw-elallas-integration` row updated to v1.0.12 coverage.
- `polylang/README.md`: skills table grew a `polylang-compatibility-audit` row (positioned as the audit companion below the implementation skills).
- Root `README.md`: the `lw-plugins/` domain blurb now reflects Elállás and LW Firewall.
- Each new skill ships an `agents/openai.yaml` interface descriptor (same pattern as the other `lw-plugins` and `polylang` skills).
- `skills-index.json` regenerated (`skill_count` 173 → 177; `lw-plugins` 8 → 11; `polylang` 6 → 7; `domain_count` unchanged at 19 — both are existing domains, so no allowlist changes were needed).

## 2026-07-07

### New domain — `learndash/` (LearnDash LMS + LearnDash WooCommerce)

A new top-level domain for making **your own** plugin, theme, import, CRM/checkout bridge, or headless client cooperate with [LearnDash LMS](https://www.learndash.com/) (`sfwd-lms`) and the LearnDash WooCommerce bridge (`learndash-woocommerce`) — integration and audit skills, not a re-implementation. The mental model that anchors the batch: **course access is not one usermeta key.** In LearnDash 5.1.6.1 a user can reach a course through direct enrollment, group enrollment, open courses, sample steps, admin auto-enroll, and free/paynow settings, all gated by product start/end windows and expiration — so authorization goes through `sfwd_lms_has_access()`, and grant/revoke goes through the public helpers (`ld_update_course_access()`, `ld_update_group_access()`, `ld_update_course_group_access()`) that also write access activity, historical `enrolled_at` timestamps, clear transients, and fire hooks — never a hand-written `course_{id}_access_from` / `learndash_group_users_{id}` meta. The running theme: **use the access API to decide access, use the helpers to change it, and respect the WooCommerce bridge's own model** — product/variation `_related_course` / `_related_group` relations, configurable grant/revoke statuses, partial refunds, subscription switches, HPOS-safe order CRUD, the silent enrollment queue, and the per-user access counter that stops one order from revoking access another still grants. Every skill is grounded in local source references against LearnDash LMS 5.1.6.1 and LearnDash WooCommerce 2.0.2.

### New skills (LearnDash LMS 5.1.6.1 / LearnDash WooCommerce 2.0.2)

- **`learndash/learndash-course-access`** — Build or audit course access and enrollment. The canonical gate is `sfwd_lms_has_access( $post_id, $user_id )` and its full decision chain (no related course, missing course, admin auto-enroll / sample steps / open courses, free/paynow, direct `course_{id}_access_from` meta, group access, the `Product` start/end window, `ld_course_access_expired()`, and the `sfwd_lms_has_access` filter) — so checking only the direct meta misses group and open-course access. Covers granting/revoking through `ld_update_course_access()` and the modern `LearnDash\Core\Models\Product` model (and everything the helper does beyond writing meta: access activity, `learndash_course_{id}_enrolled_at`, the enrollment hook, transient deletion, and why revoke intentionally keeps the historical timestamp), `ld_course_access_from_update()` for historical access dates, the read APIs (`ld_course_access_from`, `ld_course_access_expires_on`, `learndash_user_get_enrolled_courses`, `learndash_get_users_for_course`) with the forced-`$bypass_transient` and open-course query caveats, and the course-steps outline APIs (creating lesson/topic/quiz posts is not course structure). `plugin: sfwd-lms`, `plugin-version-tested: "5.1.6.1"`, `php-min: "7.4"`.
- **`learndash/learndash-group-access`** — Build or audit group membership, group-course access, group leaders, and hierarchical groups. Frames the model as three separate relationships (user → group, group → course, leader → group) and maps each to the correct helper (`ld_update_group_access`, `ld_update_course_group_access`, `ld_update_leader_group_access`, plus the `learndash_set_group_enrolled_courses` / `learndash_set_course_groups` diff helpers) and the meta each lives in (user meta vs course postmeta). Covers the read APIs (`learndash_is_user_in_group`, `learndash_get_users_group_ids`, `learndash_group_enrolled_courses`, `learndash_get_course_groups`, `learndash_user_group_enrolled_to_course`), hierarchical-group expansion that a direct `learndash_group_users_{id}` scan misses, the 5.x transient changes to several group helpers, and why group access can make `sfwd_lms_has_access()` true with no direct course meta at all. `plugin: sfwd-lms`, `plugin-version-tested: "5.1.6.1"`, `php-min: "7.4"`.
- **`learndash/learndash-woocommerce-access`** — Build or audit the LearnDash WooCommerce bridge that grants/revokes course and group access from Woo products, orders, refunds, subscriptions, switches, and order-item changes. Corrects "on completed order call `ld_update_course_access()`": the bridge tracks product/variation `_related_course` / `_related_group` relations (arrays, stored on the variation when sold through variations, not the parent), reads configurable grant/revoke statuses from `learndash_woocommerce_enrollment_status_settings` (defaults include `wc-processing` / `wc-completed` for orders and `wc-active` / `wc-pending-cancel` / `wc-on-hold` for subscriptions), handles partial refunds via `woocommerce_order_refunded`, subscription lifecycle and switches, order-item mutations and customer changes, declares HPOS compatibility (use Woo order CRUD, not postmeta SQL), can enqueue large orders into `learndash_woocommerce_silent_course_enrollment_queue`, and — critically — maintains the per-user `_learndash_woocommerce_enrolled_courses_access_counter` so one purchase/refund does not revoke access another order still grants. `plugin: learndash-woocommerce`, `plugin-version-tested: "LearnDash WooCommerce 2.0.2 + LearnDash LMS 5.1.6.1"`, `php-min: "7.4"`.
- **`learndash/learndash-rest-api`** — Build or audit REST / headless integrations. LearnDash 5.1.6.1 exposes two surfaces: classic content/relationship CRUD under `ldlms/v2` (courses, lessons/topics/quizzes, groups, users, course steps, enrollments, group memberships, progress) and a newer `learndash/v1` manifest/OpenAPI discovery surface whose experimental endpoints require the `Learndash-Experimental-Rest-Api: allow` header. Covers enablement (`LEARNDASH_REST_API_ENABLED` + the settings section, the `learndash_rest_api_enabled` filter), the default v2 route bases and why not to hard-code them (settings can override), the nested ID-keyed `/steps` request body (not `[123, 456]` arrays), the enrollment/relation endpoints and their permission model (open-course rejection via `learndash_rest_rejected_course_open`, admin-only relation writes, limited group-leader access), a headless integration checklist, and extending safely with a separate namespaced controller and explicit permission callbacks. Cross-references `wp-rest-api` for generic REST security/schema patterns. `plugin: sfwd-lms`, `plugin-version-tested: "5.1.6.1"`, `php-min: "7.4"`.

### Repo / docs

- New `learndash/README.md` with the 4-skill table and a domain intro (integration-not-reimplementation framing; the access-is-not-one-meta-key / grant-through-the-helpers / respect-the-Woo-bridge theme; verified against LearnDash LMS 5.1.6.1 and LearnDash WooCommerce 2.0.2).
- Root `README.md` domain table grew a `learndash/` row.
- `learndash` added to the three domain allowlists in lockstep — `.github/scripts/validate-skill.js`, `.github/scripts/build-skill-pr.js`, and the `.github/ISSUE_TEMPLATE/new-skill.yml` domain dropdown.
- `learndash-woocommerce-access` `plugin-version-tested` normalized from `"2.0.2; sfwd-lms 5.1.6.1"` to the repo's `" + "`-joined dual-plugin convention (`"LearnDash WooCommerce 2.0.2 + LearnDash LMS 5.1.6.1"`) so it reads consistently with the TranslatePress / Polylang / FluentCRM multi-plugin skills.
- Each skill ships an `agents/openai.yaml` interface descriptor (same pattern as the `better-route` and `polylang` domains).
- `skills-index.json` regenerated (`domain_count` 18 → 19; `skill_count` 167 → 171; new `learndash` domain with 4 skills).

### New skill — `wpml/wpml-compatibility-audit` (WPML 4.9.5)

The audit / verdict companion to the four existing WPML implementation skills. Where `wpml-overview`, `wpml-config`, `wpml-language-api`, and `wpml-string-translation` tell you *how* to make one surface compatible, this one is a workflow skill that tells you *what to inspect* across a whole plugin/theme and *how to classify* what breaks.

- **`wpml/wpml-compatibility-audit`** — Audit whether a WordPress plugin or classic theme is WPML-compatible end to end, and return a verdict (Compatible / Partially compatible / Not WPML-compatible / Not testable) plus a severity-tagged findings-and-fix-plan report. Walks each surface in order: environment detection (`ICL_SITEPRESS_VERSION`, String Translation `WPML_ST_VERSION` / `wpml_is_st_loaded()`, WooCommerce Multilingual, competing multilingual plugins), static gettext vs dynamic DB/admin-entered strings (register + `wpml_translate_single_string` on every output path, `function_exists`-guarded legacy `icl_*`), stored object IDs that need runtime `wpml_object_id` / `wpml_permalink` resolution vs deliberate historical snapshots, shortcode/block config (`<shortcode-list>` / `<shortcodes>` / `<gutenberg-blocks>`), queries and custom tables (WPML does not language-filter custom SQL — needs a language column or `wpml_switch_language` + `null` restore), WooCommerce order/product paths, and async/non-page rendering (emails, PDFs, cron, REST, exports, webhooks) that does not inherit the frontend request language. Includes a `wpml-config.xml` checklist with the strict `0|1` and `translate|copy|copy-once|ignore` value rules. Defers to the four implementation skills and `wp-i18n-audit` for the actual fixes. `plugin: sitepress-multilingual-cms`, `plugin-version-tested: "4.9.5"`, `php-min: "7.4"`.

Repo / docs:

- `wpml/README.md` skills table grew a `wpml-compatibility-audit` row (positioned as the audit companion below the four implementation skills).
- `skills-index.json` regenerated (`skill_count` 171 → 172; `wpml` domain 4 → 5; `domain_count` unchanged at 19).
- `wpml` is an existing domain, so no allowlist changes were needed — only the domain README row, this entry, and the index regen.

### New skill — `woocommerce/wc-sequential-order-numbers-pro` (SONP 1.21.9)

A compatibility/audit skill for the WooCommerce.com extension **Sequential Order Numbers Pro** (`woocommerce-sequential-order-numbers-pro`), landing in the existing `woocommerce` domain's extensions table alongside `wc-stripe-add-payment-method`.

- **`woocommerce/wc-sequential-order-numbers-pro`** — Build or audit compatibility with Sequential Order Numbers Pro (SONP). The anchoring rule: the WooCommerce order **ID** stays the immutable database primary key, while the **sequential order number** is the human-facing business number — so never build UI/emails/PDFs/CSVs/invoices/ERP payloads from `#{$order_id}`, and never parse the formatted number back into an ID (it can carry prefixes, suffixes, date tokens, leading zeroes, or a free-order identifier). Documents the plugin contract (the `_order_number` / `_order_number_formatted` / `_order_number_free` / `_order_number_meta` fields, the `woocommerce_order_number_*` format/skip-free options and the `woocommerce_order_number_current` performance-mode counters, and the public surfaces `$order->get_order_number()`, `wc_seq_order_number_pro()->find_order_by_order_number()` / `set_sequential_order_number()` / `format_order_number()`), plus: detection via `function_exists( 'wc_seq_order_number_pro' )`; auditing display across account/admin pages, emails, PDFs, invoices, REST, webhooks, exports, and ERP/CRM sync (keep both `order_id` and `display_order_number`); customer-entered-number lookups through the helper or `wc_get_orders()` on `_order_number_formatted` (never `WP_Query` over `shop_order`); programmatic-order timing (read the number at `woocommerce_new_order` priority 20 / after save, never force a number onto a `checkout-draft`); HPOS rules; why cloning/renewing/importing must strip the SONP meta (duplicate numbers are a hard accounting/support problem); the free-order separate sequence (where `_order_number` may be `-1`); custom formatting via `wc_sequential_order_numbers_formatted_order_number`; and performance mode. Ships an audit checklist, findings taxonomy, and a full test matrix (HPOS on/off, Checkout Block draft→real, admin/REST orders, skipped free orders, subscription renewals, prefixed/suffixed/zero-padded search). Cross-references `wc-hpos-compatibility`, `wc-order-lifecycle-and-items`, `wcs-subscription-hooks`, and `wc-rest-api-v4`. `plugin: woocommerce-sequential-order-numbers-pro`, `plugin-version-tested: "1.21.9"`, `woocommerce-version-tested: "10.9.3"`, `wp-version-tested: "7.0"`, `php-min: "7.4"`.

Repo / docs:

- `woocommerce/README.md` — the WooCommerce extensions table grew a `wc-sequential-order-numbers-pro` row.
- `skills-index.json` regenerated (`skill_count` 172 → 173; `woocommerce` domain 30 → 31; `domain_count` unchanged at 19).
- `woocommerce` is an existing domain, so no allowlist changes were needed.

### Updated skill — `wpml/wpml-compatibility-audit` (WPML String Translation 3.5.3 grounding)

Same-day refinement of the audit skill added above: grounded the dynamic-string guidance in the **WPML String Translation add-on** source (ST 3.5.3), since the base plugin only fires the string hooks while ST owns the handlers.

- Frontmatter: added `wpml-string-translation-version-tested: "3.5.3"`, the ST getting-started docs URL, and five `wpml-string-translation/` source-refs (`plugin.php`, `inc/functions.php`, `inc/private-actions.php`, and the two `inc/admin-texts/` files).
- Body: noted that dynamic option/admin strings are not runtime-testable when ST is absent (the hook form still degrades to original text); documented the optional fifth `$language_code` argument to `wpml_translate_single_string` for output rendered outside the original frontend request (emails, PDFs, exports, jobs); explained that `<admin-texts>` is imported by ST via `wpml_parse_config_file` / `wpml_parse_custom_config` and attaches `option_{$option}` filters (and provides no translated output without ST); added a Medium finding for "`<admin-texts>` present but the test environment has WPML core without String Translation"; and expanded the Environment report line to include the ST version.
- `skills-index.json` regenerated (content sha256 / line-count refresh for this skill; no count change — still 173 skills, `wpml` domain 5, `domain_count` 19).

### Updated skill — `woocommerce/wc-sequential-order-numbers-pro` (correct `set_sequential_order_number()` signature)

Same-day correction to the SONP skill added above: fixed the documented signature of `wc_seq_order_number_pro()->set_sequential_order_number()`. It is `( $order_id, $object = [] )`, where the first argument accepts **either** a `WC_Order` or an order ID (internally `$order_id instanceof WC_Order ? $order_id : wc_get_order( $order_id )`) and the optional second argument is the hook payload (WordPress passes the post/object as the 2nd arg on `save_post` / `woocommerce_process_shop_order_meta`); also clarified that the method is a **no-op when a number already exists**, so it never overwrites one. Added a matching inline comment to the legacy-importer repair example. `skills-index.json` regenerated (content sha256 / line-count refresh only; no count change — 173 skills, `woocommerce` domain 31, `domain_count` 19).

## 2026-07-06

### New skills

- **`plugin-scaffold/wp-plugin-update-migrations`** — Update-time version migrations, the layer `wp-plugin-lifecycle` deliberately does not cover. The anchoring fact: activation does NOT fire on an ordinary plugin update (browser updates silently deactivate/reactivate around the file swap, and an active plugin's already-loaded old code is what runs any `upgrader_process_complete` callback), so upgrade code belongs behind a boot-time version check, not in `register_activation_hook`. Covers the canonical pattern — store a schema/data version option, compare it to the code's version on `plugins_loaded`, run idempotent stepwise `v1→v2→v3` migrators behind a transient lock writing the version after each step, `dbDelta()` inside migration steps (and its limits for drops/renames/backfills), `version_compare()` for a semver diagnostics option, `upgrader_process_complete` as a hint/cache-clear only (with the single-vs-bulk `$hook_extra` shapes), long-running backfills split to WP-Cron / Action Scheduler with a progress cursor, and per-site vs network schema versions on multisite. `plugin: wordpress`, `plugin-version-tested: "7.0"`, `php-min: "7.4"`, `last-updated: "2026-07-06"`.
- **`woocommerce/wc-admin-inline-scripts`** — Small WooCommerce admin JavaScript the modern way. Corrects "WooCommerce has `wc_enqueue_js()`, so use that": it is deprecated since WC 10.4.0 in favor of `wp_add_inline_script()`, appending to a hard-to-scope global footer queue (`wc_print_js()` / `woocommerce_queued_js`) not tied to a real handle. Covers registering/enqueueing a handle and attaching inline code to it, gating enqueues by `$hook_suffix` / screen / settings tab, the jQuery-ready wrapper that `wp_add_inline_script()` does NOT add (so you wrap it yourself when migrating), `wp_json_encode()` for PHP→JS data, `'before'` for boot data vs `'after'` for behavior, the inline-only `false`-src handle for tiny glue, and common Woo admin handles (`woocommerce_admin`, `wc-enhanced-select`, `wc-shipping-zones`). `plugin: woocommerce`, `plugin-version-tested: "10.9.3"`, `php-min: "7.4"`, `last-updated: "2026-07-06"`.

### Updated skills — WooCommerce Memberships 1.29.0

Refreshed the Memberships batch from 1.28.3 to **1.29.0**, whose headline addition is the block-editor per-post content-restriction sidebar and its Abilities API / REST surface.

- **`wcm-abilities-api`** — Substantial expansion for the 1.29.0 `woocommerce-memberships/post-restriction-rules-get` and `-update` abilities and their `/wc-memberships/v1/post-restriction-rules/{id}` GET/PUT routes: the new `woocommerce-memberships-posts` category, the split permission model (plan/user-membership abilities check `manage_woocommerce`; post-restriction abilities check `manage_woocommerce_membership_plans`, with GET also reaching a numeric `edit_post` check from its integer input while UPDATE takes an array and needs a manual `edit_post` guard in wrappers), the direct-vs-inherited `editable` rule boundary, full-desired-state PUT semantics (omitted direct rules deleted, inherited-rule IDs `422`), and a safe execute shape. Corrects "these abilities have no REST routes" — the post-restriction pair does pass a framework `RestConfig`.
- **`wcm-membership-hooks`** — Abilities list gains the two `post-restriction-rules-*` entries and the split-capability note; version-specific phrasing generalized off "1.28.3".
- **`wcm-access-discounts`** — Cross-reference to the new post-restriction abilities as the editor/admin rule-configuration layer (with `wc_memberships_user_can()` remaining the runtime access decision); "translations loaded too early" note de-versioned.
- **`wcm-data-model-subscriptions-link`** — Notes the 1.29.0 `PostRestrictionRulesSerializer` / `SetPostRules` layer over the same `wc_memberships_rules` store, and the direct-vs-inherited filtering rule.

### Updated skills — plugin-scaffold

- **`wp-plugin-lifecycle`** — Now cross-references `wp-plugin-update-migrations` (in the intro, cross-references, and "does NOT cover" section) instead of hand-waving update migrations toward `upgrader_process_complete`; `plugin-version-tested` bumped to `"6.5 - 7.0"` and `last-updated` to `2026-07-06`.
- **`wp-plugin-architecture`, `-assets-loading`, `-bootstrap`, `-cron`, `-hooks`, `-options-storage`, `-rewrite-rules`** — Documentation cleanup: broken pseudo-Markdown links to WP source files (`[wp-includes/…](wp-includes/…)`, which never resolved) rewritten as plain inline code spans, so references read as `wp-includes/…` code rather than dead links.

### Repo / docs

- `plugin-scaffold/README.md` skills table grew a `wp-plugin-update-migrations` row.
- `woocommerce/README.md` core table grew a `wc-admin-inline-scripts` row; the `wcm-abilities-api` row updated to 1.29+ with the post-restriction abilities and REST routes.
- `skills-index.json` regenerated (`skill_count` 165 → 167; `plugin-scaffold` and `woocommerce` domains each +1; `domain_count` unchanged at 18).

### Repo / tooling — strict-YAML `description` normalization

Normalized every `SKILL.md` `description` that was not strict-YAML-valid so the frontmatter parses cleanly without the index builder's `parseLooseFrontmatter` fallback. 14 skills had plain multi-line descriptions containing `: ` (colon-space) or a trailing `:` — legal for the loose parser but rejected by strict `yaml.load` (and by `validate-skill.js`, which runs on the submission/PR flows). Each was converted to a `>-` folded block scalar, which preserves the exact wording (colons and all) while making strict parsing succeed.

- Converted: `better-data/bd-attribute`, `bd-security`; `better-route/br-auth-middleware`, `br-error-contract`, `br-etag-cache`, `br-idempotency`, `br-openapi`, `br-resource-policy`, `br-write-schema`; `plugin-scaffold/wp-plugin-cron`, `wp-plugin-hooks`, `wp-plugin-options-storage`, `wp-plugin-rewrite-rules`; `wordpress/wp-abilities-api`.
- Fixed latent index corruption this surfaced: for three better-route skills (`br-error-contract`, `br-resource-policy`, `br-write-schema`) the loose fallback had been mangling PHP `->` arrows into `,>` and dropping trailing sentences in the stored description. The `>-` values are faithful to the source, so `skills-index.json` now carries the complete, correct descriptions for those skills.
- Skill bodies and all other frontmatter fields are unchanged; `skills-index.json` regenerated.

## 2026-07-03

### New domain — `wpml/` (WPML / String Translation / Translation Management)

A new top-level domain for making **your own** plugin or theme work correctly on a [WPML](https://wpml.org/) (`sitepress-multilingual-cms`) multilingual site — compatibility and extension skills, not a re-implementation. The mental model that anchors the batch: **WPML translates COPIES** — each translation is a separate post/term with its own ID, linked by a `trid` in `icl_translations`, unlike live-translation plugins that rewrite one page's output. So a crossover plugin resolves translated IDs at render time, declares its translatable content in `wpml-config.xml`, and registers dynamic strings rather than hardcoding cross-language IDs/URLs. The running theme: **detect the right layer** (base `ICL_SITEPRESS_VERSION` vs the separately-installed String Translation / Media add-ons vs the bundled Translation Management), **prefer declarative `wpml-config.xml`** over runtime code, and **degrade gracefully** — every hook is a filter/action that no-ops safely when WPML or an add-on is absent. Every skill is grounded in local source line references against WPML 4.9.5.

### New skills (WPML 4.9.5 / WP 7.0)

- **`wpml/wpml-overview`** — Orient before writing WPML compatibility: the "WPML translates copies" model, detecting the base plugin (`ICL_SITEPRESS_VERSION`) vs the add-on split (String Translation `WPML_ST_VERSION`, Media `WPML_MEDIA_VERSION`, and the bundled — not separately-downloaded — Translation Management `WPML_TM_VERSION`) and which feature needs which, the three compatibility mechanisms (declarative `wpml-config.xml`, the runtime language hook API, string registration/translation), a decision matrix mapping intent to mechanism, and where WPML ships its own bundled plugin/theme compatibility (the `compatibility/` folder + hosted remote config). `plugin: sitepress-multilingual-cms`, `plugin-version-tested: "4.9.5"`, `php-min: "7.4"`.
- **`wpml/wpml-config`** — Make content translatable declaratively via `wpml-config.xml`: the honored sections (`<custom-fields>` with the `translate` / `copy` / `copy-once` / `ignore` action enum, `<custom-term-fields>`, `<custom-fields-texts>` for sub-keys inside serialized/JSON meta, `<custom-types>` / `<taxonomies>` with the `display-as-translated` and `automatic` attributes, `<admin-texts>`, `<shortcode-list>` vs the rich `<shortcodes>`, `<built-with-page-builder>`, `<gutenberg-blocks>`), file discovery + the `wpml_config_array` filter, the exact `0`/`1` boolean and action-enum values, that a typo'd `action` silently becomes "ignore", that the XSD is **not** enforced during normal parsing, and that `<admin-texts>` needs String Translation while `<gutenberg-blocks>` is handled by the bundled page-builders add-on. Ships a `reference.md` with the complete honored-section table and the sections WPML does NOT support. `plugin-version-tested: "4.9.5"`.
- **`wpml/wpml-language-api`** — Use the runtime language hook API: `wpml_current_language` / the `ICL_LANGUAGE_CODE` constant, `wpml_active_languages`, `wpml_default_language`, `wpml_object_id` to resolve a post/term's translation (with the `$return_original_if_missing` rule), `wpml_switch_language` with the mandatory `null` restore (wrap in try/finally), `wpml_permalink` / `wpml_home_url` / `wpml_element_link` for language-aware URLs, and `wpml_post_language_details` / `wpml_element_language_details` / `wpml_element_type`. All are filters/actions registered in `SitePress::api_hooks()` that no-op safely when WPML is inactive; the legacy `icl_*` functions are deprecated since 3.2. `plugin-version-tested: "4.9.5"`.
- **`wpml/wpml-string-translation`** — Register and translate a plugin's dynamic strings (option values, admin-entered labels, runtime-built text — not static gettext): `do_action('wpml_register_single_string', …)` + `apply_filters('wpml_translate_single_string', …)`, and the legacy `icl_register_string` / `icl_t` with their `function_exists` guard wrapper. The critical, source-verified caveat: these handlers live in the **String Translation add-on**, not the base — the base only FIRES the hooks, so the hook form degrades safely (register = no-op, translate = passthrough) while raw `icl_*` calls FATAL without ST. Covers ST detection (`WPML_ST_VERSION` / `wpml_is_st_loaded()`) and when to use `<admin-texts>` in `wpml-config.xml` instead. `plugin-version-tested: "4.9.5"`.

### New skill — `lw-plugins/` (Elállás for WooCommerce 1.0.11)

- **`lw-plugins/lw-elallas-integration`** — Integrate with or extend **Elállás for WooCommerce** (`elallas-for-woo`) — the EU/HU right-of-withdrawal (elállás) case-management plugin for WooCommerce (Directive 2023/2673, 415/2025 Korm. rendelet). An LW-family plugin (namespace `LightweightPlugins\Elallas`, `wp_lw_elallas_*` tables) you integrate by **consuming hooks, never editing**: the eligibility/deadline/B2B filters (`elallas_is_order_eligible` as the final composable gate, `elallas_deadline_days`, `elallas_is_order_b2b`, `elallas_delivery_date`), the case-lifecycle actions (`elallas_case_created` / `_confirmed` / `_status_changed`, `elallas_invoicing_case_created`), `elallas_pdf_html`, and `elallas_boot`. Documents the ten-value `CaseStatus` lifecycle, the four custom tables + read-only `_lw_elallas_*` order meta (with the "`$case_id` is a table row ID, not a post" trap), and the `elallas/*` LW Site Manager abilities. HPOS-safe; detect with `defined('ELALLAS_FOR_WOO_VERSION')`. Ships a `reference.md` with the full hook table, table schema, and status/options enums. `plugin: elallas-for-woo`, `plugin-version-tested: "1.0.11"`, `php-min: "8.0"`.

### Repo / docs

- New `wpml/README.md` with the 4-skill table and a domain intro (compatibility-not-reimplementation framing; the translates-copies / detect-the-layer / prefer-declarative-config / degrade-gracefully theme; verified against WPML 4.9.5 / WP 7.0).
- Root `README.md` domain table grew a `wpml/` row.
- `lw-plugins/README.md` skills table grew a `lw-elallas-integration` row; the domain intro now names Elállás for WooCommerce alongside LW LMS and LW Site Manager.
- `wpml` added to the three domain allowlists in lockstep — `.github/scripts/validate-skill.js`, `.github/scripts/build-skill-pr.js`, and the `.github/ISSUE_TEMPLATE/new-skill.yml` domain dropdown.
- Emoji removed from the two new `SKILL.md` files (a warning sign in `wpml-config`, three red-circle markers in `lw-elallas-integration`) — the repo validator requires skill text to be emoji-free.
- `skills-index.json` regenerated (`domain_count` 17 → 18; `skill_count` 160 → 165; `lw-plugins` domain 7 → 8).

## 2026-07-01

### New — `rules/` (always-on rule layer)

A new top-level `rules/` folder introducing a second artifact class alongside skills: short, always-relevant **invariants** a tool injects into every (or every code-file) turn, rather than pulling in on demand. Where a skill is *pulled* (the router matches its `description` and decides), a rule is *pushed* — guaranteeing the non-negotiables (output escaping, nonce/capability checks, i18n, HPOS-safe CRUD) are present even when the router doesn't fire. Deliberately tiny: at most one or two per topic, each deferring to the deeper skill for a full pass. Portable via a canonical MD + frontmatter (`scope` / `globs` / `always-apply`) that maps onto Cursor `.mdc`, Windsurf, Copilot `applyTo`, Claude Code `CLAUDE.md`, and Antigravity rule formats.

- **`rules/wp-core-baseline`** — WordPress security / i18n / coding-standard invariants (escape on output, unslash + sanitize input, nonce + capability on state changes, `$wpdb->prepare()`, no `__return_true` on write routes, string-literal text domains, global prefixing, `ABSPATH` guard, enqueue-not-inline). Glob-scoped to `**/*.php`. Defers to `wp-security-audit` / `wp-security-deep` / `wp-security-secrets` / `wp-i18n-audit` / `wp-phpcs-coding-standards` / `wp-rest-api`.
- **`rules/woocommerce-baseline`** — WooCommerce invariants (CRUD over raw meta for products/orders, HPOS-safe access + `FeaturesUtil::declare_compatibility`, Store API for block checkout, `wc_price()` / decimals, server-side totals, stock via APIs, template-override discipline). Builds on `wp-core-baseline`; glob-scoped to `**/*.php`. Defers to `wc-hpos-compatibility` / `wc-store-api` / `wc-rest-api-v4` / `wc-emails-classic` / `wc-variations-data` / `classic-woocommerce-template-overrides`.

### Repo / tooling

- New `rules/README.md` explaining the rule-vs-skill distinction, the frontmatter/activation model (`always-apply` vs `globs`), and a tool-mapping table (Cursor / Windsurf / Copilot / Claude Code / Antigravity).
- Root `README.md` grew a short "Rules (always-on)" section pointing at the new folder.
- `.github/scripts/validate-skill.js` — `rules/` added to the permitted-path exemptions (like `schemas/`), so rule files are maintainer-reviewed rather than run through skill validation.
- `skills-index.json` unaffected — the index generator only treats `<domain>/<slug>/SKILL.md` folders as domains, so `rules/` is ignored.

### New domain — `polylang/` (Polylang / Polylang Pro / Polylang for WooCommerce)

A new top-level domain for making **your own** plugin or classic theme work correctly on a [Polylang](https://wordpress.org/plugins/polylang/) multilingual site — compatibility and extension skills, not a re-implementation. Polylang already owns language detection, the `language` / `term_language` and `post_translations` / `term_translations` private taxonomies, translated slugs, string translation, and the Woo-specific data stores; a crossover plugin should guard and call Polylang's public API and hooks rather than reading `$_GET['lang']`, concatenating `/$lang/` URLs, or writing those taxonomies by hand. The running theme across the batch: **guard the public API** (Polylang may be inactive, have no languages, or run in admin/REST/CLI with no current language), **use the model instead of raw DB/meta writes** so caches, validation, and sync hooks run, and **feature-detect the Pro and WooCommerce layers** (`POLYLANG_PRO`, `PLLWC_Data_Store`) because they change REST fields, slug uniqueness, ACF handling, and per-language SKU checks. Every skill is grounded in local source line references against the tested versions.

### New skills (Polylang 3.8.5 / Polylang Pro 3.8.5 / Polylang for WooCommerce 2.2.2 / WC 10.9.1 / WP 7.0)

- **`polylang/polylang-language-api`** — Use the public language API safely: the load/guard pattern, `pll_current_language` / `pll_default_language` with their field and 3.4+ composite term-property behavior (and the reminder that they can return `false`, `int`, array, or a `PLL_Language` object), `pll_languages_list` with `hide_empty` / `hide_default`, localized `pll_home_url` with its `home_url()` fallback, rendered and `raw` `pll_the_languages` switchers with escaped custom markup, `pll_is_translated_post_type` / `pll_is_translated_taxonomy` and the early `pll_get_post_types` / `pll_get_taxonomies` opt-in filters (with the `$is_settings` force-on-but-hidden trick and the `after_setup_theme` caching gotcha), plus admin/REST/CLI caveats and the common mistakes (reading `$_GET['lang']`, hardcoding URL prefixes, `\OBJECT` in namespaced code). `plugin: polylang`, `plugin-version-tested: "Polylang 3.8.5"`, `php-min: "7.4"`.
- **`polylang/polylang-object-translations`** — Create, read, link, and update translated posts and terms through Polylang's model, never direct writes to the `language` / `post_translations` / `term_language` / `term_translations` taxonomies: `pll_get_post` / `pll_get_term` return semantics (integer ID, `0` on miss — compare with `> 0`, not `false`), `pll_get_*_language` / `pll_get_*_translations`, the 3.7+ `pll_insert_post` / `pll_insert_term` / `pll_update_*` wrappers with inline `translations` groups and `WP_Error` returns, `pll_set_*_language` + `pll_save_*_translations` for existing objects (and the `false`-means-unchanged nuance), the language-sensitive term-parent rule, the media-support caveat, a safe import/migration order, and the `pll_save_post` / `pll_save_term` / `pll_translate_media` / `pll_maybe_translate_term` hooks. `plugin: polylang`, `plugin-version-tested: "Polylang 3.8.5"`, `php-min: "7.4"`.
- **`polylang/polylang-pro-slugs-sync-acf`** — Polylang **Pro 3.8.5** behavior that changes compatibility, all guarded behind `POLYLANG_PRO`: translated rewrite slugs via the `pll_translated_slugs` filter + the `pll_translated_slugs` transient and the `wp_loaded` priority-1 timing/flush rules; shared slugs (never assume a globally-unique `post_name`, add language to slug queries or resolve via `pll_get_post`); the duplicate/sync model and its `pll_created_sync_post` / `pll_post_synchronized` / `pll_sync_post_fields` / `pll_copy_post_metas` / `pll_translate_post_meta` hooks (with the caution against poking `PLL()->sync_post_model` internals); and the ACF Pro (6.0+) integration — the 3.7+ "field groups are not translated" model, the five field translation strategies (`ignore` / `copy_once` / `translate` / `translate_once` / `sync`), the relationship-ID collectors/translators, and `pll_enable_acf_labels_translation` / `pll_acf_field_labels_to_translate`. `plugin: polylang-pro`, `plugin-version-tested: "Polylang Pro 3.8.5"`, `php-min: "7.4"`.
- **`polylang/polylang-rest-headless`** — REST and headless integrations across the three stacks: the core `lang` request parameter and default-language fallback, the `pll/v1/languages` endpoint schema, `pll_filtered_rest_routes` for collection routes (not single-object routes), the Pro `lang` / `translations` REST fields and their `rest_invalid_language_code` / `rest_cannot_set_language` write errors, the 3.8 **indexed-array** format for `pll_rest_api_post_types` / `pll_rest_api_taxonomies` (legacy option arrays now `_deprecated_argument()`), `pll_rest_request_object_type` for custom controllers, the Pro `pll/v1/translation` and `pll/v1/untranslated-posts` endpoints and their permission models, and Polylang-for-WooCommerce product/order/batch REST language behavior (the FIFO create queue, `lang => ''` meaning all languages). `plugin: polylang + polylang-pro + polylang-wc`, `plugin-version-tested: "Polylang 3.8.5 + Polylang Pro 3.8.5 + Polylang for WooCommerce 2.2.2"`, `php-min: "7.4"`.
- **`polylang/polylang-strings-options`** — Translate admin-configured copy and option values through Languages > Translations: `pll_register_string`'s **admin-only** registration (register on `admin_init`, not just frontend), output with `pll__` / `pll_e` / `pll_esc_html__` / `pll_esc_attr__` and specific-language `pll_translate_string` for emails/exports, the 3.8 **five-argument** `pll_sanitize_string_translation` filter (with the new `$previous` value), `PLL_Translate_Option` for recursive option-array keys and `*` wildcards (instantiated on every request that needs translated reads, not admin-only), raw-vs-translated option safety during writes/migrations, recipient-language emails/background jobs, and what not to register (tokens, per-request strings, already-`__()`'d gettext, generated HTML/JSON). `plugin: polylang`, `plugin-version-tested: "Polylang 3.8.5"`, `php-min: "7.4"`.
- **`polylang/polylang-wc-compatibility`** — Build WooCommerce extensions that work on **Polylang for WooCommerce 2.2.2**: the `PLLWC_Data_Store` product / variation / order language stores over raw meta, the `lang` query behavior (`lang => ''` restored after Woo strips empties = all languages; missing = current), variation/attribute sync (`woocommerce_variable_children_args` forced to all-languages), the `pllwc_copy_post_metas` / `pllwc_translate_product_meta` / `pllwc_translate_product_prop` hooks, stock and reserved-stock sync via the Woo stock SQL filters, per-language SKU / global-unique-ID checks and their `pllwc_language_for_*` filters, cart + Store API language behavior (`pllwc_enable_cart_translation`, `PLLWC_Store_Blocks`), order language with the `PLLWC_HPOS_Orders_Query` join and `pllwc_get_order_types` opt-in, Woo REST fields + batch create queues, and translated Woo strings/options. `plugin: polylang-wc`, `plugin-version-tested: "Polylang for WooCommerce 2.2.2 + Polylang 3.8.5 + WooCommerce 10.9.1"`, `php-min: "7.4"`.

### Repo / docs

- New `polylang/README.md` with the 6-skill table and a domain intro (compatibility-not-reimplementation framing; guard-the-API / use-the-model / feature-detect-Pro-and-Woo theme; verified against Polylang 3.8.5 / Pro 3.8.5 / Polylang for WooCommerce 2.2.2 / WC 10.9.1).
- Root `README.md` domain table grew a `polylang/` row.
- `polylang` added to the three domain allowlists in lockstep — `.github/scripts/validate-skill.js`, `.github/scripts/build-skill-pr.js`, and the `.github/ISSUE_TEMPLATE/new-skill.yml` domain dropdown.
- `skills-index.json` regenerated (`domain_count` 16 → 17; `skill_count` 154 → 160).

## 2026-06-29

### WooCommerce Subscriptions 9.0 + WC 10.9.1 batch

One new `woocommerce/` skill for the **WooCommerce Subscriptions 9.0** Subscription Plans feature (the former *All Products for Subscriptions* plugin, now bundled into WCS), plus a nine-skill refresh: the five WCS skills re-verified against **WCS 9.0.0** and four WooCommerce core skills re-verified against **WooCommerce 10.9.1**. The running theme of the batch is APFS — WCS 9.0 lets ordinary product types be sold as subscriptions via runtime meta and the `woocommerce_is_subscription` filter, so several skills gained cross-references and dedicated sections pointing at the new APFS skill.

### New skill (woocommerce-subscriptions 9.0.0 / WP 7.0)

- **`woocommerce/wcs-subscription-plans-apfs`** — Build or audit WCS 9.0+ All Products for Subscriptions / Subscription Plans integrations. Corrects the "APFS was merged into WooCommerce core" misconception (it is bundled into **WooCommerce Subscriptions**, and WCS skips the bundled subsystem if the standalone APFS plugin is active). Covers the `WC_Subscriptions_Plugin::init_apfs()` loader, product purchase mode (`disable` / `override` / `inherit`) vs plan pricing mode (`inherit` / `override` / `fixed_discount`), the full storage map (`wcsatt_subscribe_to_cart_schemes` option, `_wcsatt_schemes_status` / `_wcsatt_schemes` / `_wcsatt_storewide_selection_mode` / `_wcsatt_selected_storewide_plans` / `_wcsatt_force_subscription` product meta, `wcsatt_data.active_subscription_scheme` cart state with its string/`false`/`null` tri-state, `_wcsatt_scheme` order-item meta), the `WCS_ATT_Product` / `WCS_ATT_Product_Schemes` / `WCS_ATT_Cart` / `WCS_ATT_Order` helper APIs over raw `update_post_meta()`, the `wc/v3` storewide/product plan REST + reorder endpoints and their permission model, Store API validation (`woocommerce_store_api_validate_cart_item`, `woocommerce_store_api_subscription_plan_invalid`) plus the `woocommerce_store_api_add_to_cart_data` headless bridge, admin/bulk-edit fields, gifting, and the `wcsatt_*` extension hooks. `plugin: woocommerce-subscriptions`, `plugin-version-tested: "9.0.0"`, `php-min: "7.4"`.

### Updated skills (WooCommerce Subscriptions 8.8.1 → 9.0.0)

- **`woocommerce/wcs-subscription-hooks`** — `plugin-version-tested` 8.8.1 → 9.0.0. New "Subscription Plans / APFS hooks in WCS 9.0+" section (the `woocommerce_is_subscription` / `wcsatt_supported_product_types` / `wcsatt_product_subscription_schemes` / `wcsatt_cart_item_subscription_schemes` / `wcsatt_processed_*_scheme_data` and Store API validation hooks), a paragraph on APFS cart/order state, expanded triggers (`WCS_ATT`, `wcsatt_`, `_wcsatt_scheme`, `convert_to_sub`), APFS source-refs, and a cross-reference to the new skill. Abilities-API caveat de-versioned (no longer pinned to 8.8.1 phrasing).
- **`woocommerce/wcs-data-model-switching-gifting`** — `plugin-version-tested` 8.8.1 → 9.0.0. New "APFS / Subscription Plans storage in WCS 9.0+" section with the full APFS storage-key table and helper-API guidance, an APFS gifting note (`_subscription_gifting` written from the Subscription Plans product panel), APFS source-refs, a `develop` docs link, and a cross-reference to the new skill.
- **`woocommerce/wcs-renewal-scheduler`** — `plugin-version-tested` 8.8.1 → 9.0.0. New "WCS 9.0 date validation details" section (the minute-resolution `next_payment` vs `trial_end` comparison in `prepare_dates_for_update()`, and the period-label helper guards when `woocommerce_subscription_periods` removes a key), plus a REST caution that WCS 9.0 no longer reapplies sign-up fees when REST edits renewal / resubscribe / switch order line items. New source-refs and a `develop` docs link.
- **`woocommerce/wcs-health-check-processing`** — `plugin-version-tested` 8.8.1 → 9.0.0 (re-verified on 9.0.0). Added a `develop` docs link.
- **`woocommerce/wcs-subscription-downloads`** — `plugin-version-tested` 8.8.1 → 9.0.0 (re-verified on 9.0.0). Added a `develop` docs link.

### Updated skills (WooCommerce 10.8.0 → 10.9.1)

- **`woocommerce/wc-emails-classic`** — `plugin-version-tested` 10.8.0 → 10.9.1. New "WC 10.9 transactional email logging" section documenting `Automattic\WooCommerce\Internal\Email\EmailLogger` and the observable `woocommerce_email_sent` / `woocommerce_email_disabled` / `woocommerce_email_skipped` hooks plus the `woocommerce_email_log_enabled` / `_context` / `_add_order_note` logging filters — with the rule to treat these as observability, not domain-event triggers.
- **`woocommerce/wc-hpos-compatibility`** — `plugin-version-tested` 10.8.0 → 10.9.1. New "WCS 9.0 related-order query args under HPOS" section: the friendly `wc_get_orders()` args WCS translates under HPOS (`subscription_renewal` / `subscription_switch` / `subscription_resubscribe` → `_subscription_*` meta), with the caveat that this is a WCS-provided contract, not a core order-query one. Scope note rewritten to call this out.
- **`woocommerce/wc-rest-api-v4`** — `plugin-version-tested` 10.8.0 → 10.9.1; route catalog re-verified against 10.9.1 source. Documents that the WCS 9.0 Subscription Plans endpoints (`/wc/v3/subscriptions/storewide-plans`, `/wc/v3/products/<id>/subscription-plans`) stay on `wc/v3` and must **not** be moved to `wc/v4`. New source-refs and cross-reference to the APFS skill.
- **`woocommerce/wc-store-api`** — `plugin-version-tested` 10.8.0 → 10.9.1. New "Checkout draft order timing in WC 10.8+" section (the deferred draft-order lifecycle and which hook fires when) and a "WCS 9.0 subscription plans in Store API" section (cart/checkout plan validation + the `woocommerce_store_api_add_to_cart_data` headless bridge). Expanded triggers/source-refs and a cross-reference to the APFS skill.

### Repo / docs

- `woocommerce/README.md` — "WooCommerce Subscriptions" table grew a `wcs-subscription-plans-apfs` row.
- `skills-index.json` regenerated (`skill_count` 151 → 152; `woocommerce` domain 26 → 27). `domain_count` unchanged at 16 — existing domain, so no allowlist changes were needed.

### WooCommerce 10.9 variation swatches + variation gallery

Two new `woocommerce/` skills for the experimental WooCommerce 10.9 product-display features — visual attribute swatches and native per-variation galleries — plus a refresh of `wc-variations-data` to cross-link them. Both features are experimental and **disabled by default** in 10.9.1; the skills lead with feature-gating, prefer public WP/Woo APIs over the `@internal` core classes, and are grounded in source line references against the tested version.

### New skills (WooCommerce 10.9.1 / WP 7.0)

- **`woocommerce/wc-variation-gallery`** — Build or audit WooCommerce 10.9+ native variation galleries (the merged Additional Variation Images feature). Covers the experimental `variation_gallery` feature option `wc_feature_woocommerce_additional_variation_images_enabled`, the split storage model (primary image stays in `set_image_id()` / `_thumbnail_id`, extras go to `set_gallery_image_ids()` → `_product_image_gallery`, with the primary excluded from the gallery list), CRUD-over-raw-meta read/write helpers with per-parent `wc_delete_product_transients()` + `WC_Product_Variable::sync()` after bulk imports, REST v3 `gallery_image_ids` array writes (Woo strips the primary before saving), the classic `variable.php` gallery-swap contract (`gallery_images_html`, `window.wc_variation_gallery_defaults`, the 10.9.0 reset-snapshot block, and the `wc-product-gallery-before-destroy` / `-before-init` / `-after-init` events), admin field model, and safe legacy `_wc_additional_variation_images` migration (batched via Action Scheduler group `woocommerce-db-updates`; don't delete legacy meta). `plugin: woocommerce`, `plugin-version-tested: "10.9.1"`, `php-min: "7.4"`.
- **`woocommerce/wc-product-attribute-swatches`** — Build or audit WooCommerce 10.9+ visual attribute swatches. Covers the experimental `wc-visual` attribute type (feature ID `wc-visual-attribute`, option `woocommerce_feature_wc_visual_attribute_enabled`, gated to block themes unless a visual attribute already exists), the data model (global `pa_*` attribute taxonomy with mutually-exclusive `color` hex / `image` attachment-ID term meta — image wins, core deletes the other key), safe public-API read/write helpers that avoid the `@internal` `VisualAttributeTermMeta`, Store API opt-in reads (`__experimental_visual=true` → `__experimentalVisual`, image returns a URL not an attachment object), and the classic-theme pattern of appending accessible `<button>` swatches via `woocommerce_dropdown_variation_attribute_options_html` that drive — never replace — the native `attribute_pa_*` select. Corrects the "swatches are stored on variations" misconception (in core 10.9.1 the data is attribute-term meta). `plugin: woocommerce`, `plugin-version-tested: "10.9.1"`, `php-min: "7.4"`.

### Updated skill

- **`woocommerce/wc-variations-data`** — `last-updated` refreshed to 2026-06-29. Condensed the common-mistakes code block (folded the bulk-import / parent-stock / `WP_Query`-children antipatterns into tighter prose) and added cross-references to the new `wc-variation-gallery` skill, including routing native variation-image handling there from the "What this skill does NOT cover" section.

### Repo / docs

- `woocommerce/README.md` — "WooCommerce core" table grew two rows (`wc-variation-gallery`, `wc-product-attribute-swatches`).
- `skills-index.json` regenerated (`skill_count` 152 → 154; `woocommerce` domain 27 → 29). `domain_count` unchanged at 16 — existing domain, no allowlist changes needed.

## 2026-06-17

### New domain — `dev-tooling/` (testing & QA tooling)

A new top-level domain for the **testing / quality-assurance pipeline** around a WordPress plugin or theme — PHPUnit, PHP_CodeSniffer + WordPress Coding Standards, and PHPStan, wired through Composer and CI. Distinct from the runtime/scaffold domains: this is the developer tooling that runs *beside* the code. Deliberately WP-specific (the WP test suite, WPCS rulesets, WP PHPStan stubs) and version-sensitive, so each skill pins tested tool versions and prefers a "verify against your installed version" stance. The version-sensitive facts in these skills (versions, package names, commands, config syntax) were verified against canonical sources (WP core handbook, WP-CLI scaffold-command, WPCS/PHPCS/PHPCompatibility repos, `szepeviktor/phpstan-wordpress`, phpstan.org) and adversarially rechecked before publishing.

### New skills (PHPUnit 9.x / WPCS 3.x / PHPStan 2.x / WP 7.0)

- **`dev-tooling/wp-phpunit-test-setup`** — Stand up the harness: `wp scaffold plugin-tests` / `theme-tests` and the files it emits (`phpunit.xml.dist`, `bin/install-wp-tests.sh`, `tests/bootstrap.php`, `.phpcs.xml.dist`, CI workflow), `install-wp-tests.sh` (now **curl-based, no SVN**) + the throwaway test DB, the **PHPUnit-9.x ceiling** of the WP core suite and `yoast/phpunit-polyfills` (corrects the common "require PHPUnit ^10" mistake), composer `require-dev`/scripts, a GitHub Actions PHP×WP matrix with `shivammathur/setup-php`, and the modern `wp-env` / `wp-phpunit/wp-phpunit` alternatives. `plugin: wordpress`.
- **`dev-tooling/wp-phpunit-writing-tests`** — Write the tests: `WP_UnitTestCase` and its snake_case `set_up()`/`tear_down()` (and *why* — the PHPUnit-8 `void` return-type bridged by polyfills), per-test DB transaction rollback, the factory system (`self::factory()->post->create()`, `create_many`, `wpSetUpBeforeClass`), WP assertions, HTTP mocking via `pre_http_request`, data providers/groups, and the key correction that **`WP_UnitTestCase` is an integration test** while true unit tests use **Brain Monkey** or **WP_Mock**. Bundled `reference.md` with full runnable integration / Brain Monkey / WP_Mock / data-provider examples. `plugin: wordpress`.
- **`dev-tooling/wp-phpcs-coding-standards`** — Lint with PHP_CodeSniffer + WPCS + PHPCompatibility: the exact composer packages (and the confusing fact that `squizlabs/php_codesniffer` + `dealerdirect/phpcodesniffer-composer-installer` are still the Packagist names after the `PHPCSStandards` org move), the required `allow-plugins`, the `phpcs.xml.dist` ruleset (`WordPress`/`-Core`/`-Extra`/`-Docs`, `prefixes`, `text_domain`, `minimum_wp_version`, `testVersion`), `phpcs` (check) vs **`phpcbf`** (auto-fix), scoped `phpcs:ignore`/`disable`, and the WPCS 2.x→3.x breaking renames (`minimum_supported_version` → `minimum_wp_version`, sniffs moved to PSR12/Generic/Universal). Notes WPCS 3.x needs PHPCS 3.x and PHPCompatibilityWP stable is `^2.1` (3.0 is alpha). `plugin: wordpress`.
- **`dev-tooling/wp-phpstan-static-analysis`** — Type/logic analysis with `szepeviktor/phpstan-wordpress` (2.0.3, pulls PHPStan ^2.0 + `php-stubs/wordpress-stubs` transitively), `phpstan/extension-installer` + `allow-plugins`, the `phpstan.neon` config (levels 0–10 / `max`, the manual `vendor/szepeviktor/phpstan-wordpress/extension.neon` include), why WP needs stubs and adding `php-stubs/woocommerce-stubs` for cross-plugin analysis, the `--generate-baseline` workflow for legacy code, and the WP false positives the extension already fixes (`apply_filters` arg counts, `is_wp_error()` narrowing, hook callbacks, dynamic constants) plus the `global $wpdb` annotation. `plugin: wordpress`.

### Repo / docs

- New `dev-tooling/README.md` with the 4-skill table and a domain intro (testing/QA pipeline, WP-specific, version-sensitive framing).
- Root `README.md` domain table grew a `dev-tooling/` row.
- `dev-tooling` added to the three domain allowlists in lockstep — `.github/scripts/validate-skill.js`, `.github/scripts/build-skill-pr.js`, and the `.github/ISSUE_TEMPLATE/new-skill.yml` domain dropdown.
- `skills-index.json` regenerated (`domain_count` 15 → 16; `skill_count` 147 → 151).

### New skills — `fluentcrm/` (FluentCRM 3.1.5 + Pro 3.1.0)

Three skills extending the existing `fluentcrm/` domain past the funnel chassis into the data/model layer, automation/sequence state, and SmartCodes/segments — re-verified against FluentCRM core **3.1.5** (the existing funnel skills were tested on 2.9.87). The contact/list/tag/automation APIs are core; the Pro email-sequence and dynamic-segment material was verified against FluentCampaign Pro **3.1.0** (core 3.1.5 declares `FLUENTCRM_MIN_PRO_VERSION` 3.1.5, so the Pro classes are flagged for re-check after a Pro bump). Existing domain — no allowlist changes.

- **`fluentcrm/fluentcrm-contact-models`** — Contacts/lists/tags/user via the public API and ORM (core, no Pro): `FluentCrmApi('contacts')->createOrUpdate()` (delegates to `Subscriber::updateOrCreate()`, syncs lists/tags/custom fields, links a WP user, fires lifecycle hooks) over raw `$wpdb` / bare `Subscriber::create()`; lookup helpers; the seven-status model with the no-downgrade / strict-status / always-respect-unsubscribed write rules; `custom_values` and the `syncCustomFieldValues` delete flag; `importBulk` + `attachLists`/`attachTags`/`detach*` and the exact added/removed hooks; and `ContactsQuery` segment reads with allowlisted sort. `plugin: fluent-crm`.
- **`fluentcrm/fluentcrm-automation-sequence-models`** — Automation + Pro email-sequence state without direct table writes, and the key distinction: `FunnelSequence` (automation step, `fc_funnel_sequences`) vs FluentCampaign `Sequence` (Pro email sequence, `fc_campaigns`). `FunnelSubscriber` fields/statuses, `FunnelProcessor::startFunnelSequence()` / `startFunnelFromSequencePoint()` (not manual inserts), the `ifAlreadyInFunnel` + unique-key dedupe, the `subscribed`/`transactional` processing gate + `__force_run_actions`, batch filters, ORM progress reads, and Pro `Sequence::subscribe()` / `unsubscribe()` with a `SequenceTracker` check. Canonical `last_sequence_status` is `complete` (not `completed`). `plugin: fluent-crm`.
- **`fluentcrm/fluentcrm-smartcodes-segments`** — Custom merge tags + Pro dynamic segments: `FluentCrmApi('extender')->addSmartCode()` (callback signature, reserved group keys), the `{{group.key}}` / `##group.key##` syntax with `|` defaults and `||` transformers, parsing via `fluent_crm/parse_campaign_email_text` / `Parser::parse` and the deliberately-deferred unsubscribe/manage URLs, `fluent_crm_funnel_context_smart_codes` for automation context, Pro dynamic segments (`fluentcrm_dynamic_segments` + `fluentcrm_dynamic_segment_{slug}` returning an ORM query model, not an array), and `fluentcrm_contacts_filter_*` advanced-filter providers (mutate by reference, allowlist property/operator). `plugin: fluent-crm`.

### Repo / docs

- `fluentcrm/README.md` — three new rows (contact models, automation/sequence models, SmartCodes/segments); intro broadened beyond funnel registration to contact/automation data and dynamic segments.
- `skills-index.json` regenerated (`skill_count` 144 → 147; `fluentcrm` domain 5 → 8). `domain_count` unchanged at 15 — existing domain, so no allowlist changes were needed.

### New domain — `szamlazzhu/` (Integration for Szamlazz.hu & WooCommerce)

A new top-level domain for the WooCommerce ↔ [Számlázz.hu](https://www.szamlazz.hu) invoicing bridge **[Integration for Szamlazz.hu & WooCommerce](https://wordpress.org/plugins/integration-for-szamlazzhu-woocommerce/)** (`integration-for-szamlazzhu-woocommerce`). Compatibility skills, not a re-implementation: the plugin already owns the Számlázz.hu Agent request, invoice XML, PDF storage, order meta, automations, IPN, and Woo webhooks — a crossover plugin hooks that contract instead of sending its own invoice or duplicating checkout state. Verified against plugin 6.2.2 on WooCommerce 10.8.1.

### New skills (integration-for-szamlazzhu-woocommerce 6.2.2 / WC 10.8.1 / WP 7.0)

- **`szamlazzhu/szamlazzhu-document-xml-compatibility`** — Cooperate with document generation: the `WC_Szamlazz()->generate_invoice( $order_id, $type, $options )` mental model and the document-type → order-meta map (`invoice` / `proform` / `deposit` / `delivery` / `corrected` / `void` / `receipt`), the extension points organized by timing (`wc_szamlazz_before_generate_invoice_check` hard guard, `wc_szamlazz_invoice_line_item` per-`<tetel>`, `wc_szamlazz_xml` final XML, `wc_szamlazz_after_invoice_success` / `wc_szamlazz_document_created` post-send), blocking vs deferring auto-generation (`wc_szamlazz_should_generate_auto_invoice`), HUF (0-decimal) vs foreign-currency rounding and keeping net/VAT/gross/unit consistent, Action Scheduler deferral (`wc-szamlazz` group, the async hooks), Pro webhooks/IPN and `wc_szamlazz_ipn_request_parameters` order-number mapping, multilingual line text, and HPOS-safe order access throughout. `plugin: integration-for-szamlazzhu-woocommerce`.
- **`szamlazzhu/szamlazzhu-vat-checkout-compatibility`** — Keep B2B VAT/tax-number checkout consistent across surfaces: the canonical data contract (classic field `wc_szamlazz_adoszam`, order meta `_billing_wc_szamlazz_adoszam` + validation payload `_wc_szamlazz_adoszam_data`, user meta, Store API namespace `wc-szamlazz-vat-number`, session `vat-number-data`), reading the number HPOS-safely via the plugin helper, mapping another plugin's VAT field into the invoice with `wc_szamlazz_xml_adoszam` / `_eu`, populating canonical meta at `woocommerce_checkout_create_order` / `woocommerce_store_api_checkout_update_order_from_request`, classic vs Checkout-Block/Store-API flows, the NAV/VIES validation-result and message filters, EU VAT exemption as session-only state, subscription-renewal meta copying, and treating VAT numbers as protected billing data. `plugin: integration-for-szamlazzhu-woocommerce`.

### Repo / docs

- New `szamlazzhu/README.md` with the 2-skill table and a domain intro (compatibility-not-reimplementation framing; verified 6.2.2 / WC 10.8.1).
- Root `README.md` domain table grew a `szamlazzhu/` row.
- `szamlazzhu` added to the three domain allowlists in lockstep — `.github/scripts/validate-skill.js`, `.github/scripts/build-skill-pr.js`, and the `.github/ISSUE_TEMPLATE/new-skill.yml` domain dropdown.
- `skills-index.json` regenerated (`domain_count` 14 → 15; `skill_count` 142 → 144).

### New domain — `elementor/` (Elementor)

A new top-level domain for building **[Elementor](https://elementor.com)** addon / companion plugins — the developer-extension pattern (like `jetformbuilder/` and `jet-engine/`), not a compatibility domain. Four skills covering the Dynamic Tags extension surface plus a deprecations audit. The running theme: the Dynamic Tags **infrastructure ships in free Elementor** (`Elementor\Core\DynamicTags\*`) while the editor picker and AJAX query control are **Pro**, so the skills extend the free base classes, feature-detect Pro, and degrade gracefully. Every claim is grounded in source line references against the tested version (Elementor 4.0.7 free / 4.0.4 Pro).

### New skills (Elementor 4.0.7 free / 4.0.4 Pro / WP 7.0)

- **`elementor/elementor-dynamic-tag-register`** — Register a custom Dynamic Tag: the modern `elementor/dynamic_tags/register` action + `$manager->register( new MyTag() )` (an **instance**), with the legacy `elementor/dynamic_tags/register_tags` + `register_tag( $class )` (a **string**) pair flagged as deprecated since 3.5.0; the four required methods (`get_name` / `get_title` / `get_group` / `get_categories`), `register_group()`, bootstrap timing on `elementor/loaded`, extending the **free** `Tag` / `Data_Tag` bases (not the Pro `Pro_Tag`) for portability, and the Pro-feature reality (free Elementor registers zero tags of its own; Pro ships ~34 behind a license check). `plugin: elementor`.
- **`elementor/elementor-dynamic-tag-fields`** — The body of a tag: `Tag` (echoes via `render()`, content type `ui`) vs `Data_Tag` (returns via `get_value()`, content type `plain`); the value-kind declaration via `get_categories()` and the `Module::*_CATEGORY` constants (so the right controls accept the tag); settings via `register_controls()` (not the deprecated `_register_controls()`) with `Controls_Manager` types; and the fallback asymmetry — a `Tag` gets Before / After / Fallback automatically (applied on empty `render()` output), a `Data_Tag` gets none and must register a `fallback` control and consult it in `get_value()`. Has `reference.md` (full control-type catalog + complete worked `Tag` / `Data_Tag`). `plugin: elementor`.
- **`elementor/elementor-dynamic-tag-ajax-select`** — Pick one item from a large dataset (products / posts / terms / users) without freezing the editor: why a preloaded `SELECT2` hangs the panel at scale, the Pro AJAX query control (`QueryControlModule::QUERY_CONTROL_ID` + `autocomplete` with `QUERY_OBJECT_POST|TAX|AUTHOR|USER|ATTACHMENT`, search-scoped server-side so catalog size is irrelevant), using it inside a Dynamic Tag, that you write **no** `wp_ajax_` handler (Pro owns it), and the required `class_exists( QueryControlModule::class )` feature-detect that degrades to a manual ID `TEXT` field. `plugin: elementor-pro`.
- **`elementor/elementor-deprecations`** — Audit addon code for deprecated Elementor APIs and deprecate your own correctly: the central `Deprecation` class (3.1+) and its six methods (each carrying name + version + replacement, so the list is **source-greppable**), the underscore→no-underscore method renames (`_register_controls` → `register_controls`, `_content_template` → `content_template`, …), the 3.5.0 registration-hook renames (`*_registered` / `register_tags` / `finder/categories/init` → `*/register`), and the debugging gotcha that Elementor's PHP `_deprecated_*` notices need `WP_DEBUG` **and** `ELEMENTOR_DEBUG` within a 4-major window (`SOFT=4` / `HARD=8`). Has `reference.md` (extraction recipe + per-version snapshot). `plugin: elementor`.

### Repo / docs

- New `elementor/README.md` with the 4-skill table and a domain intro (free infrastructure vs Pro picker/AJAX; extend-free-bases-and-degrade framing).
- Root `README.md` domain table grew an `elementor/` row.
- `elementor` added to the three domain allowlists in lockstep — `.github/scripts/validate-skill.js`, `.github/scripts/build-skill-pr.js`, and the `.github/ISSUE_TEMPLATE/new-skill.yml` domain dropdown.
- `skills-index.json` regenerated (`domain_count` 13 → 14; `skill_count` 138 → 142).

### New domain — `translatepress/` (TranslatePress)

A new top-level domain for the [TranslatePress](https://translatepress.com) multilingual plugin, following the same one-domain-per-third-party-plugin pattern as `wp-rocket/`, `redis-object-cache/`, and `fluentcrm/`. These are **compatibility** skills — they make your own plugin/theme behave correctly when TranslatePress is active, rather than extending TranslatePress itself. The domain spans the free core **TranslatePress Multilingual** (`translatepress-multilingual`) and the paid **TranslatePress Business** add-ons (SEO Pack, Multiple Domains, Navigation Based on Language, Translator Accounts, Browse as User Role, Automatic User Language Detection).

### New skills (TranslatePress Multilingual 3.2.1 + Business 1.8.2 / WP 7.0)

- **`translatepress/translatepress-output-compatibility`** — Build plugin/theme output so TranslatePress can translate it: render real server-side front-end text (not opaque data attributes), keep dynamic JS markup stable instead of replacing app roots, and exclude only values that must stay literal via the `data-no-translation` / `data-no-auto-translation` / `data-no-dynamic-translation` / `data-no-translation-href` attributes and the `trp_no_translate_selectors` / `trp_no_auto_translate_selectors` / `trp_skip_selectors_from_dynamic_translation` filters (with the smallest selector, never `.content` / `main`). Covers gettext discoverability, never building a parallel per-language store for ordinary strings, not translating nonces/tokens/IDs/SKUs/API responses, language-aware (and host-aware under Different Domain per Language) HTML cache keys, AJAX/REST fragment language context, the Automatic Language Detection cookie/popup interaction, and the rule that TranslatePress language state is presentation — not an authorization boundary. Cross-links the three sibling TranslatePress skills and `wp-i18n-audit`. `plugin: translatepress-multilingual + translatepress-business`.
- **`translatepress/translatepress-url-seo-compatibility`** — Keep URLs, routing, slugs, and SEO output correct under TranslatePress core URL rewriting and the Business SEO Pack / Multiple Domains add-ons: use WordPress URL APIs and the documented `url_converter->get_url_for_language()` instead of manual `/en/` prefixing or slug concatenation; register public CPT/taxonomy rewrites deterministically (SEO Pack owns translated slugs, and skips uniqueness changes for non-public types); avoid raw `$_SERVER['REQUEST_URI']` routing (SEO Pack temporarily rewrites it on `plugins_loaded` priority 3); steer custom endpoints with `trp_is_rest_api` / `trp_is_admin_link` / `trp_is_form_for_request_uri` / `trp_allow_redirect_to_translated_url`; handle translated WooCommerce `product` / `product-category` / `product-tag` permalinks; mark never-rewrite external links with `data-no-translation-href`; account for Different-Domain host filtering and disabled sitemap caching; and never cache absolute URLs, canonical, `og:url`, sitemap XML, or JSON-LD across languages/mapped domains. Cross-links the sibling skills and `wc-store-api`. `plugin: translatepress-multilingual + translatepress-business`.
- **`translatepress/translatepress-language-ui-navigation`** — Build TranslatePress-aware language UI and navigation: prefer built-in switchers, then `trp_custom_language_switcher()` with a `data-no-translation` wrapper and `hreflang` (never hand-built switcher URLs, which break subdirectory mode / unpublished languages / translated slugs / Different Domain per Language); use the current core `[language-include]` / `[language-exclude]` conditional shortcodes with `enable_translation`, treating legacy `[trp_language]` as deprecated; render menus through `wp_nav_menu()` / `wp_get_nav_menu_items()` so the Navigation Based on Language add-on can hide language-limited items (`_trp_menu_languages`) including nested children; preserve Translator Accounts (`translate_strings`) admin-bar/Translate-Site access when hiding the admin bar; avoid irreversible write side effects during Browse as User Role / translation-editor previews (gate behind POST + nonce + capability); and keep the Automatic User Language Detection popup/hello bar uncovered by sticky headers / consent banners. Cross-links the sibling skills and `wp-accessibility-audit`. `plugin: translatepress-multilingual + translatepress-business`.
- **`translatepress/translatepress-email-notification-compatibility`** — Send plugin / WooCommerce / transactional emails in the recipient's language: prefer `wp_mail()` (core filters subject/body at priority 1 and switches to the first recipient's preferred language — so send separate emails when recipients differ); for custom-rendered templates or non-`wp_mail()` transports, switch with `trp_switch_language()` / `trp_restore_language()` and never leave the language switched, and use `trp_translate()` for isolated strings; for cron / CLI / webhook jobs pick the target language from durable data (`trp_language` user/order meta, default-language fallback) not the current request; preserve WooCommerce order `trp_language` meta via HPOS-safe order APIs (no raw `wp_postmeta` SQL) and correct unusual recipients with `trp_woo_email_language`; allow `[language-include]` / `[language-exclude]` in admin-editable bodies; and never translate names, addresses, order numbers, SKUs, coupon codes, tokens, or payment IDs. Core-side email translation lives in `translatepress-multilingual`; cross-links the sibling skills, `wc-store-api`, and `wp-i18n-audit`. `plugin: translatepress-multilingual`.

### Repo / docs

- New `translatepress/README.md` with the 4-skill table and a domain intro (free core vs Business add-ons; compatibility-not-extension framing).
- Root `README.md` domain table grew a `translatepress/` row.
- `translatepress` added to the three domain allowlists in lockstep — `.github/scripts/validate-skill.js`, `.github/scripts/build-skill-pr.js`, and the `.github/ISSUE_TEMPLATE/new-skill.yml` domain dropdown — so future contributor PRs / form submissions targeting the domain pass validation.
- `skills-index.json` regenerated (`domain_count` 12 → 13; `skill_count` 134 → 138).

## 2026-06-15

### New domain — `redis-object-cache/` (Redis Object Cache)

A new top-level domain for the free/OSS [Redis Object Cache](https://wordpress.org/plugins/redis-cache/) plugin (`redis-cache` by Rhubarb Group), following the same one-domain-per-third-party-plugin pattern as `wp-rocket/`.

### New skills (redis-cache 2.8.0 / WP 7.0)

- **`redis-object-cache/wp-redis-object-cache`** — Configure, audit, troubleshoot, and extend the `redis-cache` plugin. Covers the `wp-content/object-cache.php` drop-in lifecycle and the five distinct states agents conflate (plugin-active vs drop-in-installed vs valid vs current vs Redis-connected), the `wp redis status|enable|disable|update-dropin` command behavior (status is read-only; enable/disable/update-dropin write the drop-in and may flush Redis), the full `WP_REDIS_*` constant surface (connection, auth, Unix socket / TLS, prefixing + selective flush, client selection, and topology — servers / sentinel / cluster / shards), Predis/PhpRedis/Relay/Credis client choice and their topology limits, correct `wp_cache_*` usage with the `$found` flag and intentional groups (`wp_cache_add_non_persistent_groups()` / `wp_cache_add_global_groups()` / `wp_cache_supports('flush_group')`), the `redis_object_cache_*` lifecycle/runtime hooks and `redis_cache_*` behavior filters, metrics/diagnostics with credential masking, and the critical operational rules (don't equate "plugin active" with "cache enabled"; never touch the drop-in or flush Redis as a casual check; always set a unique `WP_REDIS_PREFIX` / `WP_CACHE_KEY_SALT` on shared Redis; selective flush needs both prefix and `WP_REDIS_SELECTIVE_FLUSH`). Cross-links `wp-query-cache`, `wp-filesystem-api`, `wp-cli-extending`, `wp-security-audit`. `plugin: redis-cache`, `plugin-version-tested: "2.8.0"`, `wp-version-tested: "7.0"`, `php-min: "7.2"`, `license: GPLv3`.

### Repo / docs

- New `redis-object-cache/README.md` with the 1-skill table.
- Root `README.md` domain table grew a `redis-object-cache/` row (next to `wp-rocket/`).
- `redis-object-cache` added to the three domain allowlists in lockstep — `.github/scripts/validate-skill.js`, `.github/scripts/build-skill-pr.js`, and the `.github/ISSUE_TEMPLATE/new-skill.yml` domain dropdown — so future contributor PRs / form submissions targeting the domain pass validation.
- `skills-index.json` regenerated (`domain_count` 11 → 12; `skill_count` 133 → 134).

### LW LMS refresh (v1.3.0 → v1.5.1) + new WP-CLI operations skill

The `lw-plugins/` LW LMS cluster re-verified against local **lw-lms v1.5.1**, plus one new skill for the operational WP-CLI commands introduced in v1.4.0. The two version deltas that matter across the cluster: **v1.4.0** added the operational WP-CLI workflow, the `lw_lms_settings_tabs` companion-settings-tab filter (shared `options.php` saving via `SettingsPage::get_settings_group()`), and made single-course REST `content` public (only lesson content stays access-gated); **v1.5.0** added read-time WooCommerce Memberships access for paid courses via `_lw_lms_membership_plan_ids` / `MembershipChecker` (no DB schema change, no access row written). v1.5.1 is a maintenance release.

### New skills

- **`lw-plugins/lw-lms-wp-cli-operations`** — The day-to-day LW LMS WP-CLI commands added in v1.4.0, verified against v1.5.1: `wp lw-lms course create|list|delete|set-section`, `lesson create|list|assign`, `enroll`, `revoke`, `force-complete`. Documents `CliResolver` argument resolution (numeric ID / slug / login / email), the repository calls each command makes (`AccessRepository::grant()` / `revoke()`, `ProgressRepository::mark_course_completed()`) and the enrollment / progress hooks they fire, plus the CLI footguns: `enroll` always passes `source_id = null` so `--source` alone does not create a distinct access row (the unique key is `(user_id, course_id, source_id)`); `course set-section` and `lesson assign` are separate operations; `force-complete` writes progress, not access; there is no dry-run flag. Explicitly **not** `wp lw-lms migrate-learndash` (that stays in `lw-lms-learndash-migration`). `plugin: lw-lms`, `plugin-version-tested: "1.5.1"`, `php-min: "8.1"`.

### Updated skills (lw-lms 1.3.0 → 1.5.1)

- **`lw-plugins/lw-lms-backend-extend`** — `plugin-version-tested` 1.3.0 → 1.5.1. New "Version deltas that matter" section (v1.3.0 → v1.5.1). Added the v1.4.0 `lw_lms_settings_tabs` filter and `SettingsPage::get_settings_group()` settings-extension pattern, the `lw_lms_attachment_downloaded` action, and the v1.5.0 WooCommerce Memberships read-time access path (`_lw_lms_membership_plan_ids` / `MembershipChecker`, no access row). Reorganized; routes the WP-CLI operational commands out to the new `lw-lms-wp-cli-operations` sibling. BETA notice and references rewritten to point at the in-repo `CHANGELOG.md` instead of guessing.
- **`lw-plugins/lw-lms-rest-frontend`** — `plugin-version-tested` 1.3.0 → 1.5.1. New "Version deltas that matter" section. Corrects the single-course `content` field — since v1.4.0 it is PUBLIC marketing/about content, no longer gated behind `access.has_access` (only lesson content via `/lessons/{id}` stays gated); open-course preview lessons stay accessible to guests. Documents the v1.5.0 denied-paid-course `access.memberships` payload (linked WooCommerce Memberships plans) alongside `products` / `subscriptions` / `subscription_variations`, plus `content_raw` (editors only).
- **`lw-plugins/lw-lms-abilities`** — `plugin-version-tested` 1.3.0 → 1.5.1. Frontmatter `description` refreshed; notes that the v1.4.0 WP-CLI/settings work and the v1.5.0 Memberships access work added no new `lw-lms/*` abilities (the surface is still `list-courses` / `get-course` / `get-progress` / `set-progress` / `get-options`).
- **`lw-plugins/lw-lms-learndash-migration`** — `plugin-version-tested` 1.3.0 → 1.5.1. Frontmatter `description` refreshed; notes the v1.4.0 WP-CLI release added operational commands but did not change the `migrate-learndash` flow, and routes those non-migration commands to `lw-lms-wp-cli-operations`.

### Repo / docs

- `lw-plugins/README.md` — new `lw-lms-wp-cli-operations` row; the four LW LMS skill descriptions refreshed for v1.5.1 (Memberships access, public course content, companion settings tabs, no-new-abilities note).
- `skills-index.json` regenerated (`skill_count` 132 → 133; `lw-plugins` domain 6 → 7). `domain_count` unchanged at 11 — the domain already existed, so no allowlist changes were needed.

## 2026-06-14

### WooCommerce batch — classic-theme Woo + Subscriptions/Memberships refresh

Seven new skills and a six-skill refresh, all WooCommerce-family. Four classic-theme WooCommerce skills extend the `theme-development/` domain to the shop-rendering surface a classic PHP theme actually touches; three new `woocommerce/` skills cover the Subscriptions Health Check / downloads surfaces and the Memberships Abilities API. The six updated skills are re-verified against **WooCommerce Subscriptions 8.8.1** and **WooCommerce Memberships 1.28.3**.

### New skills (classic-theme WooCommerce, WC 10.8.1 / WP 7.0)

- **`theme-development/classic-woocommerce-theme-support`** — Declare and audit WooCommerce support in a classic PHP theme: `add_theme_support( 'woocommerce' )`, `wc_current_theme_supports_woocommerce_or_fse()`, supported vs unsupported rendering, the shop/single content wrappers (`woocommerce_before_main_content` / `woocommerce_after_main_content`), product image widths, `product_grid`, gallery zoom / lightbox / slider support, Woo body/post classes, conditional asset loading via `is_woocommerce()` / `is_shop()` / `is_product()`, and the classic-theme vs Woo block-template boundary.
- **`theme-development/classic-woocommerce-template-overrides`** — Create and audit WooCommerce template overrides from a classic theme: the `yourtheme/woocommerce/` override path, `WC()->template_path()`, `wc_get_template()` / `wc_get_template_part()`, `woocommerce.php` vs page templates, `WC_TEMPLATE_DEBUG_MODE`, template `@version` headers, the WooCommerce Status outdated-template check, hook/filter-first customization, child themes, escaping, and when **not** to override cart / checkout / account / email templates.
- **`theme-development/classic-woocommerce-shop-loop`** — Build and audit WooCommerce shop/archive loops and product cards: `archive-product.php`, `content-product.php`, product taxonomy templates, `woocommerce_product_loop()`, `woocommerce_product_loop_start/end()`, `wc_get_loop_prop()`, `wc_get_template_part( 'content', 'product' )`, `wc_product_class()`, loop hooks, sale flash, thumbnails, ratings, price, add-to-cart ARIA, result count, ordering, pagination, the no-products state, grid columns, and avoiding raw `WP_Query` / postmeta product loops.
- **`theme-development/classic-woocommerce-single-product`** — Build and audit WooCommerce single product templates: `single-product.php`, `content-single-product.php`, `woocommerce_before_single_product`, product gallery hooks, `woocommerce_single_product_summary`, add-to-cart templates for simple / variable / grouped / external products, variation-form accessibility, tabs, upsells, related products, structured-data hook preservation, `WC_Product` CRUD methods, image-gallery support, reviews, and avoiding fragile overrides of `product-image.php` / `variable.php`.

### New skills (WooCommerce extensions)

- **`woocommerce/wcm-abilities-api`** — WooCommerce Memberships 1.28+ WordPress Abilities API reference: the `woocommerce-memberships/*` abilities (`plans-create` / `-delete` / `-get` / `-list` and `user-memberships-create` / `-delete` / `-get` / `-list`), ability category slugs, `wp_register_ability` / `wp_get_ability` registration requirements, permission callbacks, input/output schemas, annotations, and the guardrails for privileged agent / headless / admin automation against Memberships. `plugin: woocommerce-memberships`, `plugin-version-tested: "1.28.3"`.
- **`woocommerce/wcs-health-check-processing`** — WooCommerce Subscriptions 8.8+ Health Check & Processing Reliability playbook: diagnose missing renewal schedules and subscriptions that should support automatic renewal, the Resolve actions, dedicated Action Scheduler processing, web cron support, the `wcs_health_check_candidates` / `wcs_health_check_runs` candidate tables under WooCommerce → Status → Subscriptions, logs, AJAX nonces, and queue-tuning filters such as `wcs_external_trigger_rate_limit_window`. `plugin: woocommerce-subscriptions`, `plugin-version-tested: "8.8.1"`.
- **`woocommerce/wcs-subscription-downloads`** — WooCommerce Subscriptions built-in Subscription Downloads reference: linking downloadable products to subscription products via the `woocommerce_subscription_downloads` mapping table, downloadable-file sharing settings, download permission grants/revokes, email download lists, switch cleanup, the performance setting that avoids zero-cost line items, and WCS Gifting download-permission edge cases. `plugin: woocommerce-subscriptions`, `plugin-version-tested: "8.8.1"`.

### Updated skills (WooCommerce Subscriptions 8.8.1 / Memberships 1.28.3)

- **`woocommerce/wcs-renewal-scheduler`** — `plugin-version-tested` 8.6.0 → 8.8.1. New "Same-gateway failed-renewal retries in WCS 8.8+" and "Processing reliability in WCS 8.8+" sections.
- **`woocommerce/wcs-subscription-hooks`** — `plugin-version-tested` 8.6.0 → 8.8.1. New "Health Check and Processing reliability" section and an "Abilities API caveat" (cross-links `wcs-health-check-processing`).
- **`woocommerce/wcs-data-model-switching-gifting`** — `plugin-version-tested` 8.6.0 → 8.8.1. Documents the WCS 8.8+ 5-argument `wcs_switch_proration_extra_to_pay` signature (the `WCS_Switch_Cart_Item` switch object arrives as the 5th arg; use `accepted_args` `5`, don't infer switch context from cart data); cross-links `wcs-subscription-downloads`.
- **`woocommerce/wcm-access-discounts`** — `plugin-version-tested` 1.28.1 → 1.28.3. New "Boot-time safety" section — don't call Memberships restriction APIs at file load / early bootstrap (1.28.3 hardened the "translations loaded too early" paths during WP-Cron / WP-CLI); register with a file-scope `class_exists( 'WC_Memberships_Loader' )` check and run access checks request-time.
- **`woocommerce/wcm-membership-hooks`** — `plugin-version-tested` 1.28.1 → 1.28.3. New "Abilities API" section (routes to the new `wcm-abilities-api` skill).
- **`woocommerce/wcm-data-model-subscriptions-link`** — `plugin-version-tested` 1.28.1 → 1.28.3. New "REST and directory data boundaries" section.

### Repo / docs

- `theme-development/README.md` — intro extended to mention classic-theme WooCommerce integration; new `## WooCommerce (classic theme)` section with the 4-skill table.
- `woocommerce/README.md` — "WooCommerce Subscriptions" table grew by 2 rows (`wcs-health-check-processing`, `wcs-subscription-downloads`); "WooCommerce Memberships" table grew by 1 row (`wcm-abilities-api`).
- Root `README.md` — `theme-development/` domain row now mentions classic-theme WooCommerce integration.
- `skills-index.json` regenerated (`skill_count` 125 → 132; `theme-development` 12 → 16; `woocommerce` 23 → 26) so the machine-readable catalog and its CI sync check include the new skills. `domain_count` unchanged at 11 — both domains already existed, so no allowlist changes were needed.

## 2026-06-12

### New skills

- **`wordpress/wp-accessibility-audit`** — Audit or implement accessibility for WordPress plugin admin screens, frontend plugin output, and classic themes against WCAG 2.2 Level A/AA and the WordPress accessibility patterns. Covers the ARIA-vs-native decision order, accessible form field names (`<label for>`, `aria-labelledby`, `aria-describedby` for help/errors, `aria-invalid`, `<fieldset>`/`<legend>`), icon-only button names via `.screen-reader-text` / `aria-label`, keyboard reachability and deliberate focus management (no positive `tabindex`, `:focus-visible`, modal focus return), `wp.a11y.speak()` polite/assertive live announcements for AJAX UI, color contrast / 200% zoom / text-spacing / reduced-motion / WCAG 2.2 target-size (24px) rules, landmarks / heading order / data-table scope, informative-vs-decorative media alt text, and WAI-ARIA APG patterns for custom widgets — plus a severity guide, an audit workflow, and a common-mistakes list. `plugin: wordpress`, `plugin-version-tested: "7.0"`, `php-min: "7.4"`.

### Repo / docs

- Root `wordpress/README.md` skills table grew a `wp-accessibility-audit` row.
- `skills-index.json` regenerated (`skill_count` 124 → 125; `wordpress` domain 22 → 23) so the machine-readable catalog and its CI sync check include the new skill.

## 2026-06-11

### New domains

- **`theme-development/`** — Classic (non-FSE / non-block) PHP WordPress theme skills, verified against WP 7.0. See [`theme-development/README.md`](theme-development/README.md).

### Classic theme batch (12 skills, WP 7.0)

A full classic-PHP-theme domain — the surface a theme author touches end to end, with the gotchas AI assistants get wrong (FSE/block assumptions leaking into classic themes, raw template output, unstable widget IDs, `query_posts()`, hand-built `<img>` tags). Every skill is `plugin: wordpress`, `plugin-version-tested: "7.0"`, `php-min: "7.4"`, and explicitly scoped to classic themes — no `theme.json` / `templates/*.html` assumptions.

### New skills

- **`theme-development/classic-theme-structure`** — The overall shape of a modern classic theme: required `style.css` + `index.php`, `functions.php` as bootstrap, `after_setup_theme` / `wp_enqueue_scripts`, `get_theme_file_uri()` / `get_theme_file_path()`, `wp_head` / `wp_body_open` / `wp_footer`, the recommended `assets/` `inc/` `template-parts/` `page-templates/` `languages/` layout, child-theme-safe paths, theme supports, menus, sidebars, and what belongs in a plugin instead of a theme. The "where do theme files and hooks belong" scaffolding skill.
- **`theme-development/classic-template-hierarchy`** — Choose, create, or audit which PHP template file WordPress loads: `index.php` fallback, `front-page.php` vs `home.php`, `page.php` + custom page templates, `single.php` / `singular.php`, the `archive.php` / taxonomy / category / tag / author / date / search / 404 / attachment chain, `header.php` / `footer.php` / `comments.php` / `searchform.php`, `get_template_part()` with `$args`, child-theme override order, `template_include`, and why `template_redirect` should not include-and-exit.
- **`theme-development/classic-theme-loop-template-parts`** — The main Loop (`have_posts()` / `the_post()`), archive/search/single/page content choices, `get_template_part()` with `$args`, `content-none.php`, `post_class()`, secondary `WP_Query` loops with `wp_reset_postdata()`, `rewind_posts()`, pagination, single post navigation, and the canonical bugs: `query_posts()`, nested loops without reset, raw globals in template parts, missing no-results states.
- **`theme-development/classic-theme-navigation-menus`** — Register and render nav menus: `register_nav_menus()` on `after_setup_theme`, `wp_nav_menu()` with `theme_location` / `container` / `container_aria_label` / `fallback_cb => false`, `has_nav_menu()`, mobile toggle buttons with `aria-controls` / `aria-expanded`, safe filters for menu attributes and classes, when to avoid custom walkers, and the accessibility/security traps around raw menu meta and anchor-based toggles.
- **`theme-development/classic-theme-sidebars-widgets`** — Widget areas: `widgets_init`, `register_sidebar()` with stable IDs, the `before_widget` / `before_title` wrappers, `dynamic_sidebar()`, `is_active_sidebar()`, `get_sidebar()`, `sidebar-{name}.php`, `show_in_rest`, semantic aside/footer/header areas, block-widget-era compatibility, and the mistakes that break sites: missing or post-release-changed IDs, hardcoded widgets, bad wrapper placeholders, rendering empty sidebars.
- **`theme-development/classic-theme-comments-discussion`** — Comments output: `comments_template()`, `comments.php`, `post_password_required()`, `have_comments()`, `wp_list_comments()`, comment pagination, `comment_form()`, threaded `comment-reply` script loading, closed-comment messaging, accessible comment navigation, escaping comment titles/labels, and the mistakes: custom comment forms, missing password guards, loading `comment-reply` globally, broken walker callbacks, comments on unsupported post types.
- **`theme-development/classic-theme-media-images`** — Featured images and media output: `add_theme_support( 'post-thumbnails' )`, `add_image_size()`, `set_post_thumbnail_size()`, `the_post_thumbnail()` / `get_the_post_thumbnail()`, `wp_get_attachment_image()`, responsive `srcset` / `sizes`, `loading` / `decoding` / `fetchpriority`, attachment alt text, decorative images, theme asset images, regeneration requirements, and the CLS-breaking traps: hand-built `<img>` tags, full-size archive images, removed dimensions.
- **`theme-development/classic-theme-customizer`** — Add Customizer options for classic themes: `customize_register`, `WP_Customize_Manager`, settings / sections / controls, `theme_mod` vs `option`, `sanitize_callback` / `validate_callback`, `WP_Customize_Color_Control`, allowlisted select values, `postMessage` + `customize_preview_init`, selective-refresh partials, escaping `get_theme_mod()` in templates, and the bugs: raw Customizer values, missing sanitization, `postMessage` without preview JS.
- **`theme-development/classic-theme-assets-build`** — Frontend asset loading: `wp_enqueue_scripts`, child-theme-safe `get_theme_file_uri()` / `get_theme_file_path()`, cache-busting with `filemtime()`, script args (`strategy`, `in_footer`), conditional enqueues, `comment-reply`, RTL style data, inline data via `wp_json_encode()` + `wp_add_inline_script()`, build output folders, preload / resource hints, and the mistakes: hardcoded tags, enqueues inside templates, invalid file paths.
- **`theme-development/classic-theme-i18n-textdomain`** — Theme internationalization: `style.css` `Text Domain` / `Domain Path`, slug-matching domains, `load_theme_textdomain()` / `load_child_theme_textdomain()` on `after_setup_theme`, WP 6.7+ early-translation warnings, escaped translation functions, `_x` / `_n`, translator comments, placeholders, JS translation setup, and the mistakes: variable text domains, string concatenation, raw translated output, wrongly named theme `.mo` files.
- **`theme-development/classic-theme-accessibility-semantics`** — Accessibility and semantic HTML: `language_attributes()`, `wp_head()`, `body_class()`, `wp_body_open()`, landmarks, skip links, focus management, `screen-reader-text`, heading order, nav/button semantics, `aria-controls` / `aria-expanded`, forms and labels, image alt handling, icon accessibility, reduced-motion CSS, search forms, and the common failures: hover-only menus, hidden focus outlines, fake buttons, missing main landmarks, unlabeled controls.
- **`theme-development/classic-theme-security-standards`** — Secure modern classic-theme code: template output escaping (`esc_html` / `esc_attr` / `esc_url` / `wp_kses_post`), `wp_json_encode`, translation escaping, `wp_unslash` + sanitize input, validation, nonces and capability checks for theme forms, safe `template_include` / `get_template_part`, enqueued assets instead of inline tags, `$wpdb->prepare`, WPCS naming / filenames, namespacing / prefixing, no shorthand PHP tags, no closing PHP tag. The cross-cutting review skill for `functions.php`, `header.php`, `404.php`, template parts, and any classic theme code touching request data or dynamic output.

### Repo / docs

- Root `README.md` domain table grew a `theme-development/` row.
- New `theme-development/README.md` with the 12-skill table.
- `theme-development` added to the three domain allowlists in lockstep — `.github/scripts/validate-skill.js`, `.github/scripts/build-skill-pr.js`, and the `.github/ISSUE_TEMPLATE/new-skill.yml` domain dropdown — so future contributor PRs / form submissions targeting the domain pass validation.
- `skills-index.json` regenerated (`domain_count` 10 → 11, `skill_count` 112 → 124) so the machine-readable catalog and its CI sync check include the new domain.
- `.gitignore` — ignore `*.csv` / `*.xlsx` so spreadsheet exports never get committed.

## 2026-05-27

### WooCommerce 10.8 batch

Five new WooCommerce core skills covering the order / cart / checkout / saved-cards / background-jobs surfaces that were missing from the domain, plus an eight-skill refresh of the existing WC skills against the WooCommerce 10.8.0 release. All new and updated skills are `plugin-version-tested: "10.8.0"`.

### New skills

- **`woocommerce/wc-order-lifecycle-and-items`** — Work safely with WooCommerce order statuses, payment completion, status hooks, order items, line-item meta, totals, and stock side effects. Covers `payment_complete()` vs `update_status()`, `woocommerce_order_status_*` hook ordering and args, `woocommerce_order_status_changed`, `woocommerce_order_payment_status_changed`, `WC_Order_Item_Product`, `add_item()`, `calculate_totals()`, stock reduction/restoration hooks, HPOS-safe CRUD, and why not to instantiate the base `WC_Order_Item`. The "my paid order skipped its lifecycle side effects" and order-item-meta-confusion skill.
- **`woocommerce/wc-cart-checkout-classic`** — Customize the classic (shortcode) WooCommerce cart and checkout with `woocommerce_add_cart_item_data`, `woocommerce_get_item_data`, `woocommerce_before_calculate_totals`, `woocommerce_cart_calculate_fees`, `woocommerce_checkout_fields`, `woocommerce_after_checkout_validation`, `woocommerce_checkout_update_order_meta`, and `woocommerce_checkout_create_order_line_item`. Covers cart-key merging, absolute price mutation, fees, classic checkout fields, order-line meta vs order meta, HPOS-safe order saves, and the Checkout Block / Store API boundary. Solves missing / duplicated cart and order-item data.
- **`woocommerce/wc-store-api`** — Build against the WooCommerce Store API (`/wp-json/wc/store/v1`) for shopper-facing products / cart / checkout, the Cart & Checkout Blocks, and headless carts. Covers route choice, the Nonce header (`wp_create_nonce('wc_store_api')`) vs Cart-Token, Store API sessions / CORS / rate limits, `woocommerce_store_api_register_endpoint_data`, `/cart/extensions` + `extensionCartUpdate`, payment requirements, the `related` product-query pitfall, and when to use WC REST `wc/v4` instead. The Store-API-vs-REST boundary skill for block and headless work.
- **`woocommerce/wc-payment-tokens`** — Store and use WooCommerce saved payment methods through `WC_Payment_Tokens` and `WC_Payment_Token_CC` safely. Covers provider token vs raw card data, tokenization gateway support, creating / updating / deleting / defaulting tokens, My Account nonce and ownership checks, `get_customer_tokens` / `get_customer_default_token` / `get_order_tokens`, attaching tokens to orders, gateway ID filtering, custom token tables, hooks, HPOS-safe order use, and checkout saved-token validation. The data layer behind saved cards and add-payment-method flows (pairs with `wc-stripe-add-payment-method`).
- **`woocommerce/wc-action-scheduler-jobs`** — Queue and run WooCommerce background jobs with Action Scheduler. Covers `as_enqueue_async_action`, `as_schedule_single_action`, `as_schedule_recurring_action`, `as_schedule_cron_action`, `as_has_scheduled_action`, `as_next_scheduled_action`, `as_unschedule_action`, `as_unschedule_all_actions`, groups, scalar args, the WP-CLI runner, activation / deactivation scheduling, batching, idempotency, and the important WC 10.8 DB-store gotcha that `$unique` prevents another pending / running action with the same hook and group — NOT one per argument set. Use when moving slow order / product / customer work out of requests or status hooks.

### Updated skills (WooCommerce 10.8.0)

- **`woocommerce/wc-rest-api-v4`** — route catalog re-verified against WC 10.8 source; scope line extended from "expanded through 10.7" to "through 10.8" with stricter 10.8 order/product response behavior. New "WC 10.8 behavior changes" section: `status=any` order listings now **exclude `checkout-draft`** (aligned with `exclude_from_search` statuses) — request `status=checkout-draft` explicitly to audit draft checkout orders.
- **`woocommerce/wc-payment-gateway`** — WC 10.8 reverted the checkout-evidence validation that had briefly been added inside `WC_Order::payment_complete()`; skill now states explicitly that this does **not** make `payment_complete()` a security boundary (gateways still verify provider signatures, transaction IDs, amounts, currencies, and order ownership). Notes the new `Skeleton` component exposed through the Checkout Blocks payment-method `components` prop for block-gateway loading states (JS affordance; PHP contract unchanged).
- **`woocommerce/wc-hpos-compatibility`** — new "WC 10.8 HPOS changes worth knowing" section. The plugin-author contract is unchanged, but internals shifted enough that direct-table assumptions are even riskier: the `wp_wc_orders_meta` `meta_key_value` index was reshaped during the cycle and restored to `(meta_key(50), meta_value(20))` by the `wc_update_10802_restore_orders_meta_key_value_index` migration after a performance regression.
- **`woocommerce/wc-emails-classic`** — new "WC 10.8 email additions" section documenting two template-level filters added to `templates/emails/email-order-details.php` (order-summary heading / order-number visibility); guidance to use them before overriding the whole template for those small tweaks.
- **`woocommerce/wc-product-search-select`** — new "Visibility and capability note (WC 10.8)": the AJAX handler filters candidates through `wc_products_array_filter_readable()`, and WC 10.8 fixed hidden-product search visibility — don't assume hidden/private products appear for every admin-like request. The pre-rendered `<option selected>` loop is what preserves a saved hidden product's label.
- **`woocommerce/wc-shipping-providers`** — new "WC 10.8 REST note": the v4 Fulfillments surface is flat (`/wc/v4/fulfillments?order_id=<id>`, `/wc/v4/fulfillments/<id>`, `/wc/v4/fulfillments/providers`), not nested under `/orders/<id>/...`; WC 10.8 tightened unauthenticated access to guest order fulfillments — require explicit ownership checks before exposing them to customer-facing code. Provider count phrasing bumped to "WC 10.8 ships ~70 built-in providers".
- **`woocommerce/wc-customer-and-sessions`**, **`woocommerce/wc-shipping-method`** — `plugin-version-tested` bumped to `10.8.0` and `last-updated` refreshed; content re-verified against the 10.8 surface.

### Repo / docs

- `woocommerce/README.md` — "WooCommerce core" table grew by 5 rows (`wc-order-lifecycle-and-items`, `wc-cart-checkout-classic`, `wc-store-api`, `wc-payment-tokens`, `wc-action-scheduler-jobs`).

## 2026-05-25

### New skills

- **`wordpress/wp-admin-notices`** — Render WordPress admin notices via the four core hooks (`admin_notices`, `network_admin_notices`, `user_admin_notices`, `all_admin_notices`) and the WP 6.4+ `wp_admin_notice()` / `wp_get_admin_notice()` helpers. Covers the four severity classes (`notice-error/-warning/-info/-success`), `is-dismissible`, per-user persisted dismissal via `user_meta` + REST endpoint, screen targeting via `get_current_screen()`, transient-backed flash notices after `wp_safe_redirect()`, and the `wp_admin_notice_args` / `wp_admin_notice_markup` filters. Pairs naturally with the `wp-admin-settings-api` skill (settings save → flash notice on redirect).
- **`wordpress/wp-cli-extending`** — Add custom WP-CLI commands to a plugin via `WP_CLI::add_command( $name, $callable, $args )`. Class-based command pattern with PHPDoc-driven synopsis, positional vs `--flag` args, the I/O helpers (`WP_CLI::success` / `log` / `warning` / `error` / `confirm` / `debug`), formatted output via `WP_CLI\Utils\format_items()` + `--format=table|csv|json|yaml|count`, progress bars with `WP_CLI\Utils\make_progress_bar()`, `WP_CLI::runcommand()` for invoking other commands, the lifecycle hook system (`before_wp_load`, `before_invoke:<cmd>`, `after_invoke:<cmd>`), and the canonical `defined( 'WP_CLI' ) && WP_CLI` registration guard. Tested against WP-CLI 2.10–2.11 / WP 6.0–7.0.
- **`wordpress/wp-filesystem-api`** — Read, write, copy, delete, chmod files from a plugin via the `WP_Filesystem` abstraction instead of bare PHP (`fopen` / `file_put_contents` / `unlink`). Covers the full bootstrap (`require_once ABSPATH . 'wp-admin/includes/file.php'` → `request_filesystem_credentials()` → `WP_Filesystem()` → `$wp_filesystem->*` methods), the four transports (direct / ssh2 / ftpext / ftpsockets) selected by `get_filesystem_method()`, the `FS_METHOD` / `FS_CHMOD_FILE` / `FS_CHMOD_DIR` constants, the credentials form flow, and when to fall back to `wp_handle_upload()` / `wp_upload_dir()` instead. The hard requirement to use this on shared hosts where PHP cannot directly write files outside its own ownership.
- **`wordpress/wp-locale-and-dates`** — Handle dates, times, and numbers in plugins with the modern (WP 5.3+) locale-aware helpers — `wp_date()`, `current_datetime()`, `wp_timezone()`, `get_gmt_from_date()` / `get_date_from_gmt()`, `mysql_to_rfc3339()`, `number_format_i18n()` — and document the legacy foot-guns to avoid: `current_time('timestamp')` returns an offset-summed *not-quite-Unix* integer (looks like a timestamp, isn't), `date_i18n()` has timezone-handling quirks that bit half the ecosystem before 5.3, and `mysql_to_rfc3339()` doesn't actually produce strict RFC 3339 (no timezone suffix). Covers `timezone_string` vs `gmt_offset` fallback, the storing site-local + UTC MySQL columns pattern, REST date emission, and locale-aware number formatting.

### Updated skills

- **`wordpress/wp-admin-settings-api`** — Failure-mode clarification in the "Three identifiers" section: previously the skill said "if slugs drift, nothing renders and saves silently fail" — actually two distinct failure modes from the same bug. Render side: `do_settings_sections()` finds no matching `$page`, silently outputs nothing. Save side: `options.php` (verified line 249) calls `wp_die()` with the exact message *"Error: The `<group>` options page is not in the allowed options list"* — the form post is dropped BEFORE any `sanitize_callback` runs. Critical-rules entry updated to match (replaced the misleading `Cheatin&#8217; uh?` reference, which was the pre-WP-4.7 wording, with the current `wp_die()` message). `reference.md` tabbed-page example: split combined `isset()` check so `sanitize_key()` runs on `wp_unslash()`-ed value BEFORE the tab allowlist check — the previous form sanitized only when `$tabs[ $_GET['tab'] ]` already existed, leaving the lookup itself reading unslashed magic-quoted input on hosts where magic quotes haven't been stripped yet.

### Repo / docs

- `wordpress/README.md` — skill table grew by 4 rows (`wp-admin-notices` appended to the admin UI cluster; `wp-cli-extending`, `wp-filesystem-api`, `wp-locale-and-dates` follow as standalone infrastructure / locale skills).

## 2026-05-24

### WordPress 7.0 AI Client skill

The `wp-ai-client` cross-reference placed in the 2026-05-21 batch (from `wp-abilities-api` and `wp-connectors-api`) is now backed by a real skill. Completes the WP 7.0 trio: Abilities API (machine-readable capabilities), Connectors API (external-service credentials), AI Client (provider-agnostic generation).

### New skills

- **`wordpress/wp-ai-client`** — WordPress 7.0 WP AI Client. Provider-agnostic text / image / speech / video / JSON / ability-powered generation. Covers the `wp_ai_client_prompt()` builder entry point, `WP_AI_Client_Prompt_Builder` fluent chain, `wp_supports_ai()` / `is_supported_*` capability gating, `using_model_preference()` modality + feature requirements (chat / image / speech / video / structured-output / system-instruction / function-calling / tool-use), the `generate_*` / `generate_*_result` method pairs, `WP_Error` handling at every step, ability-powered prompts via `->using_abilities( 'core/get-site-info', … )` and the `WP_AI_Client_Ability_Function_Resolver` allowlist (the FIRST boundary — the ability's `permission_callback` still runs after), connector-backed provider configuration (the Connectors API is where API keys live), and prompt prevention filters for safe feature gating.

### Admin UI cluster (7 skills)

Native WordPress admin UI patterns that plugins consistently reimplement from scratch (custom drag-and-drop libraries, ad-hoc settings forms, hand-rolled media pickers) instead of using core's bundled surface. This cluster surfaces the WP-native flow for each, with the non-obvious gotchas — the parts AI assistants tend to invent wrong defaults for. All seven verified against WP 6.0 – 7.0, PHP 7.4+.

- **`wordpress/wp-admin-settings-api`** — Build plugin settings pages with the Settings API instead of custom form handlers. Covers `register_setting()`, `add_settings_section()`, `add_settings_field()`, `settings_fields()`, `do_settings_sections()`, `add_settings_error()`, `settings_errors()`, `admin_init` registration, `<form method="post" action="options.php">`, `sanitize_callback`, the `$option_group` vs `$page` distinction, single-array option storage (one row in `wp_options` per plugin), tabbed pages, `show_in_rest` schemas, custom option capabilities via `option_page_capability_{$option_group}`, and the canonical mistake of POSTing to your own handler instead of `options.php`.
- **`wordpress/wp-admin-list-table`** — Build admin record tables by extending `WP_List_Table`. Required `require_once`, constructor `singular` / `plural` / `ajax` args, `prepare_items()`, `get_columns()`, `column_cb()`, `column_default()`, `get_sortable_columns()`, `get_bulk_actions()`, `process_bulk_action()`, `extra_tablenav()`, pagination via `set_pagination_args()`, row actions, search, views, Screen Options per-page settings, sortable `orderby` / `order`, AND the plugin CSRF gap — `check_admin_referer( 'bulk-' . $this->_args['plural'] )` MUST run before acting on `current_action()` (core's own list tables enforce this; plugin subclasses constantly forget).
- **`wordpress/wp-admin-form-controls`** — Core admin form-control widgets: `wp-color-picker`, `jquery-ui-datepicker`, `jquery-ui-autocomplete`, `wp-pointer`. Correct script/style enqueues (datepicker's missing CSS is the #1 trap), `wpColorPicker` change / clear callbacks, datepicker `yy-mm-dd` formatting paired with strict server-side sanitization (the picker's format is display-only), autocomplete `source` shapes with `response()` for AJAX, core user/tag suggest, and `wp-pointer` dismissal through the `dismiss-wp-pointer` AJAX action.
- **`wordpress/wp-admin-media-frame`** — Open the standard Media Library picker from plugin admin. Screen-gated `wp_enqueue_media()`, the `media-editor` dependency, `wp.media( { frame, title, button, library, multiple } )` config, `library` filters (`type` / MIME / `uploadedTo` / `author`), `multiple: true` vs `multiple: 'add'`, `select` and `open` events, reading attachments via `frame.state().get('selection').first().toJSON()`, attachment `sizes`, frame caching, pre-selecting existing attachments, and the canonical rule — save attachment IDs (not URLs) in options/meta.
- **`wordpress/wp-admin-codemirror`** — Embed WP's bundled CodeMirror in admin via `wp_enqueue_code_editor()` + `wp.codeEditor.initialize()`. MIME / file mode selection for CSS / JS / JSON / HTML / PHP / SQL / Markdown / YAML; the **critical `false` return** when the user disabled syntax highlighting in their profile (causes silent breakage if you blindly init); passing settings to JS; the bare textarea ID requirement for `initialize( 'mytextarea', settings )`; reading values with `instance.codemirror.getValue()`; the `wp_code_editor_settings` filter for global defaults; linter handles (`csslint`, `htmlhint`, `htmlhint-kses`, `jsonlint`) WP auto-enqueues per MIME; and the `.refresh()` call required after un-hiding a tabbed / accordion editor.
- **`wordpress/wp-admin-drag-and-drop`** — Build admin drag-and-drop UI with core's bundled jQuery UI Sortable / Draggable / Droppable, optional `jquery-touch-punch` for mobile, `wp-api-fetch` for REST persistence, and `wp-a11y.speak()` for screen-reader announcements. Flat reorder lists, connected lists / kanban columns, palette-to-dropzone clones, hierarchical tree indentation, REST order persistence, and the keyboard reorder controls accessibility audits will flag the absence of. The "use core, don't bundle Sortable.js / dnd-kit / react-dnd" guidance — they're already loaded.
- **`wordpress/wp-admin-postbox-sortable`** — Wire up WordPress postboxes on custom plugin admin pages with collapse, drag sorting, Screen Options visibility, and core persistence. `add_meta_box()`, `do_meta_boxes()`, the `postbox` script, `postboxes.add_postbox_toggles( pageId )`, the `.meta-box-sortables` / `.postbox` / `.hndle` DOM contract, AND the two nonce fields plugins forget — `closedpostboxesnonce` and `meta-box-order-nonce` — without which core's collapse/order persistence silently no-ops. Guidance to use raw `jquery-ui-sortable` (the `wp-admin-drag-and-drop` skill) for non-postbox repeater rows.

### Updated skills

- **`wordpress/wp-html-api`**, **`wordpress/wp-query-cache`**, **`wordpress/wp-utf8-text`** — references section: dropped the bogus `[filename](filename)` markdown links on `wp-includes/...` paths (the links resolved relative to the skill folder, not to a real WP source tree) in favour of plain `code` spans. No content change; cosmetic / correctness fix only.

### Repo / docs

- `wordpress/README.md` — skill table grew by 8 rows (added `wp-ai-client` after `wp-connectors-api`, then a 7-row admin UI cluster after `wp-query-cache`).

## 2026-05-21

### lw-lms skill split (all verified for lw-lms 1.3.0)

The single `lw-lms-frontend-build` skill was retired in favour of three more narrowly-scoped sibling skills, so consumers / agents pick up only the surface they need (REST consumer, Abilities surface, or one-time LearnDash migration) instead of the whole bundle. `lw-lms-backend-extend` keeps its role as the backend extension hub and now routes the three new topics out.

### New skills

- **`lw-plugins/lw-lms-rest-frontend`** — Build a custom frontend against the headless `/wp-json/lms/v1` REST API. Replaces and supersedes the retired `lw-lms-frontend-build` skill. Covers the public list/single course endpoints, the auth+access-gated lessons / progress (GET+POST) / per-course progress / download endpoints, the conditional `content` field (present only when `access.has_access === true`), and paid-course `access` carrying `products` + `subscriptions` + `subscription_variations` (variation-level WC subscription upsells since 1.2.15). Nonce / Application Password auth patterns and the `_embed` rule for `featured_media`.
- **`lw-plugins/lw-lms-abilities`** — Consumer / reviewer reference for the built-in `lw-lms/*` Abilities API surface registered by the plugin itself: `list-courses`, `get-course`, `get-progress`, `set-progress`, `get-options`. Documents the dual registration model (Site Manager bridge when present, standalone WP 6.9+ Abilities API fallback at `wp_abilities_api_init` priority 20, `did_action()` guards prevent double-registration). Calling pattern uses `/wp-json/wp-abilities/v1/abilities/lw-lms/.../run` with arguments wrapped in `input`. Output schemas per ability since v1.2.16, including `total_pages` / `page` / `per_page` on `list-courses`. Critical — feature-detect with `function_exists('wp_register_ability')`, not by checking for Site Manager.
- **`lw-plugins/lw-lms-learndash-migration`** — Plan, run, or review the one-time WP-CLI LearnDash → LW LMS migration (`wp lw-lms migrate-learndash --dry-run --verbose`). Maps `sfwd-courses` / `sfwd-lessons` into `course` / `lesson` posts, writes `_lw_lms_migrated_to` reverse mappings on source posts, builds one generated section per course from `ld_course_steps`, extracts LearnDash / Elementor / embed video URLs into `_lw_lms_video`. Rerunnable (skip-if-exists by title, refresh mapping) but explicitly NOT a synchronization tool — does not migrate quizzes, certificates, groups, assignments, user progress, enrollments, or drip rules.

### Retired skills

- **`lw-plugins/lw-lms-frontend-build`** — folded into `lw-lms-rest-frontend` (broader scope: now covers all consumer-side REST topics including download endpoints and access shape, not just "build a frontend").

### Updated skills

- **`lw-plugins/lw-lms-backend-extend`** — frontmatter `description` tightened (extension-contract focus, routes abilities / frontend / migration topics out to the new sibling skills instead of trying to summarize them). Fixed `source-refs:` paths — drop the leading `lw-lms-main/` directory prefix (was a leftover from the upstream `main`-branch zip layout, never matched real installs). Cross-references rewritten to point at the new sibling skills (`lw-lms-rest-frontend`, `lw-lms-abilities`, `lw-lms-learndash-migration`). `last-updated: 2026-05-21`.

### Repo / docs

- `lw-plugins/README.md` skill table grew from 4 rows to 6 (added `lw-lms-rest-frontend`, `lw-lms-abilities`, `lw-lms-learndash-migration`; removed `lw-lms-frontend-build`).

### WordPress 7.0 readiness

WordPress 7.0 is landing with three surfaces that change what plugins should be doing in JS asset registration, Abilities, and external-service connection metadata. Two existing skills (`wp-abilities-api`, `wp-plugin-assets-loading`) updated against the 7.0 field guide + dev notes; one new skill (`wp-connectors-api`) added for the new Connectors API. Cross-references to a future `wp-ai-client` skill are placed but the skill itself is not in this batch.

### New skills

- **`wordpress/wp-connectors-api`** — WordPress 7.0 Connectors API. The registry for external-service connection metadata that powers the new Settings > Connectors screen and AI provider credentials for the WP AI Client. Covers the public lookup API (`wp_get_connector`, `wp_get_connectors`, `wp_is_connector_registered`), registration on the `wp_connectors_init` action with a `WP_Connector_Registry` instance, required vs optional shape fields (`name` / `type` / `authentication.method` required; `description` / `logo_url` / `credentials_url` / `setting_name` / `constant_name` / `env_var_name` / `plugin.file` / `plugin.is_active` optional), `api_key` vs `none` auth, the env > constant > database option priority for API keys, the `connectors_{$type}_{$id}_api_key` default `setting_name` generator, the masked-but-not-encrypted DB key reality (prefer env / constant for production), default AI connector metadata (`anthropic`, `google`, `openai`) plus `akismet`, WP AI Client registry auto-discovery for AI providers (do NOT duplicate-register them), the canonical unregister-modify-register override pattern, and the rule against building public plugin contracts on the still-experimental `@wordpress/connectors` script module.

### Updated skills

- **`wordpress/wp-abilities-api`** — bumped tested-version to **WP 6.9 – 7.0**. New WP 7.0 client-side surface: `@wordpress/abilities` (client-only registry) and `@wordpress/core-abilities` (bridge that fetches server-registered abilities over REST and exposes them via the same client API). Documents the `wp_enqueue_script_module( '@wordpress/core-abilities' )` enqueue, the `await ready` pattern, the `registerAbilityCategory` → `registerAbility` order (categories must exist first), and `executeAbility()` input/output schema validation. New WP AI Client integration section — `wp_ai_client_prompt()->using_abilities( 'core/get-site-info', … )` and the `WP_AI_Client_Ability_Function_Resolver` allowlist contract (the ability's `permission_callback` still runs; the resolver allowlist is the FIRST boundary). New REST surface: `/wp-json/wp-abilities/v1/categories` list + single endpoints. WP 7.0 REST cleanup strips `sanitize_callback` / `validate_callback` / `arg_options` from ability schemas before exposing to clients — put public constraints in JSON Schema keywords. Identifier rule sharpened — PHP server-side accepts exactly two slash-separated segments; the JS registry accepts 2–4 segments, but two-segment form is required for abilities that round-trip through PHP / REST / WP AI Client. Cross-reference added to a future `wp-ai-client` skill. Common-mistakes section grew a JS "category not registered first" antipattern.
- **`plugin-scaffold/wp-plugin-assets-loading`** — bumped tested-version to **WP 6.3 – 7.0**. New WP 7.0 args field on `wp_enqueue_script()`: `module_dependencies` (array of registered script module identifiers) lets a classic script dynamically import script modules — but the classic script MUST set either `in_footer => true` or `strategy => 'defer'`, otherwise it can run before the import map exists. New `wp_set_script_module_translations( $module_id, $domain, $path )` (WP 7.0) for script-module i18n; pairs with `wp_set_script_translations()` for classic scripts (use the matching API per script type). Critical-rules list grew two new rules: footer-or-defer requirement for classic scripts using `module_dependencies`, and the matched translation API per script type.

### Repo / docs

- `wordpress/README.md` — `wp-abilities-api` row rewritten for the WP 7.0 client-side surface; added `wp-connectors-api` row.
- `plugin-scaffold/README.md` — `wp-plugin-assets-loading` row mentions WP 7.0 `module_dependencies` and `wp_set_script_module_translations()`.

## 2026-05-10

### New domains

- **`fluentcrm/`** — FluentCRM extension-point skills. See [`fluentcrm/README.md`](fluentcrm/README.md).

### New skills (FluentCRM 2.9.87 / FluentCampaign Pro)

- **`fluentcrm/fluentcrm-overview`** — Orient skill for FluentCRM extension development. Free / Pro split (FluentCRM = funnel chassis; FluentCampaign Pro = integrations + advanced actions / benchmarks), plugin paths and constants, the bootstrap order (`fluentcrm_loaded` → `fluentcrm_addons_loaded` → `fluent_crm/after_init`), the model layer (`Subscriber`, `Funnel`, `FunnelSequence`, `FunnelSubscriber`, `FunnelMetric`), the global helpers (`FluentCrmApi`, `fluentCrmDb`, `FunnelHelper`), the contact lifecycle hooks (`fluent_crm/contact_created`, `_updated`, `_email_changed`, `_custom_data_updated`), the smart-code extension filter (`fluent_crm/extended_smart_codes`), and a decision matrix for picking the right extension contract.
- **`fluentcrm/fluentcrm-funnel-trigger`** — Extend `BaseTrigger` to start a FluentCRM automation from a custom event. Four abstract methods, the auto-injected `__force_run_actions` field, the canonical `isProcessable` / `run_multiple` / `ifAlreadyInFunnel` guard, the `source_trigger_name` / `source_ref_id` metadata for `FunnelProcessor::startFunnelSequence`. Critical lifecycle — register on `fluentcrm_loaded` priority below 10, NEVER on `fluent_crm/after_init`. `FunnelHandler::handle` runs on `fluentcrm_addons_loaded` and locks in `actionArgNum=1` if `fluentcrm_funnel_arg_num_{name}` is absent — multi-arg hooks like `lw_lms_after_grant` silently drop args past the first.
- **`fluentcrm/fluentcrm-funnel-action`** — Extend `BaseAction` to add a sequence step that runs per-contact when an automation reaches it. Three abstract methods, the per-step `handle($subscriber, $sequence, $funnelSubscriberId, $funnelMetric)` signature, and the canonical skip / failure semantics — `handle` ONLY overrides status on early-return, because `FunnelProcessor::processSequence` already marks the sequence `'complete'` BEFORE dispatch. Status string canon is `'complete'` (NOT `'completed'`); both the sequence-subscriber row (via `FunnelHelper::changeFunnelSubSequenceStatus`) AND the `FunnelMetric` (`->status` + `->save()`) need updating on skip.
- **`fluentcrm/fluentcrm-funnel-benchmark`** — Extend `BaseBenchMark` to add a goal / wait point that pauses sequence execution until a matching event occurs (tag applied, list joined, course completed, custom event). Three abstract methods, Optional vs Essential semantics, the `can_enter` direct-entry toggle, the `assertCurrentGoalState` filter, `FunnelProcessor::startFunnelFromSequencePoint` as the canonical resume entry — NOT `startFunnelSequence` (that starts a new run). Benchmarks share the action listener with triggers via `FunnelHandler::mapTriggers`, so the `fluentcrm_funnel_arg_num_{name}` timing applies.
- **`fluentcrm/fluentcrm-rest-options`** — Register a custom AJAX option list for FluentCRM trigger / action / benchmark editor pickers. Pairs `'type' => 'rest_selector', 'option_key' => '<key>'` in a settings field with `add_filter('fluentcrm_ajax_options_<key>', $cb, 10, 3)` server-side. Filter signature `($options, $search, $includedIds)` returns `[{id, title}]`. Critical — pre-selected IDs must always be returned regardless of `$search` or the editor renders saved values as raw IDs instead of human labels.

### Updated skills

- **`lw-plugins/lw-lms-backend-extend`** — bumped tested-version to **lw-lms 1.3.0**. New canonical enrollment hook `lw_lms_after_grant` (5 args) replaces the v1.2.x shim pattern; new `lw_lms_after_revoke` (3 args) and `lw_lms_pre_grant` filter (6 args). Free-course implicit enrollment so `after_grant` fires for free as well as Woo / manual paths. New `ProgressRepository::mark_course_completed($user_id, $course_id)` force-complete helper. Read API split — `AccessQueries` / `ProgressQueries` for reads, `AccessRepository` / `ProgressRepository` writes-only. `lw_lms_lesson_completed` / `lw_lms_course_completed` now fire from the repository / completion tracker so CLI / cron / programmatic completions are no longer silent. Added "name = `lw_lms_after_grant`, NOT `lw_lms_user_enrolled`" misconception correction; flagged the `WooCommerceChecker` / `SubscriptionVariationChecker` runtime-check (no enrollment row, no hook) as a coverage gap.
- **`lw-plugins/lw-lms-frontend-build`** — bumped tested-version to **lw-lms 1.3.0**. Documents the v1.2.15 paid-course `access.subscription_variations` field (variation-level WC subscription upsells with `parent_id` / `variation_id` / `name` / `attributes` / `price` / `url`) alongside `products` and `subscriptions`. Notes v1.3.0 free-course implicit enrollment (server-side, transparent to the frontend but fires downstream automation).
- **`woocommerce/wcm-membership-hooks`** — added "Active-detection canon" section: at registration time use `class_exists('WC_Memberships_Loader')` (file-scope, race-free) NOT `function_exists('wc_memberships')` or `class_exists('WC_Memberships')` (both declared inside the plugin's `plugins_loaded:10` callback — load-order race). Added `wc_memberships_get_user_membership_statuses($with_labels, $prefixed)` as the canonical status registry (honours the `wc_memberships_user_membership_statuses` filter). Added `set_start_date()` / `set_end_date()` semantics — empty string defaults to `current_time` / clears the end date (the canonical "never expires" pattern). Updated `wc_memberships_create_user_membership` notes (throws `SV_WC_Plugin_Exception` on missing plan).

### Repo / docs

- `fluentcrm` added to the validator and submission-form domain allowlists (`.github/scripts/validate-skill.js`, `.github/scripts/build-skill-pr.js`, `.github/ISSUE_TEMPLATE/new-skill.yml`).
- `jet-engine` retroactively added to the same three allowlists (was missing since the domain was introduced — would have failed validation on any future jet-engine PR).
- Root `README.md` domain table grew a `fluentcrm/` row.
- `lw-plugins/README.md` descriptions refreshed for the lw-lms 1.3.0 hook surface.

## 2026-05-02

### New skills (better-route 0.6.0)

- **`better-route/br-jwks-jwt-auth`** — RS256/ES256 JWT verification from JWKS via `Rs256JwksJwtVerifier`, `JwksProviderInterface`, `HttpJwksProvider`, `StaticJwksProvider`, and `JwtBearerTokenVerifierAdapter`. Strict JOSE — exact `kid` match, `none` and `HS*` rejected, HTTPS-only JWKS URL, single `refresh()` on key miss, transient cache + `better_route/jwks_refresh` action.
- **`better-route/br-hmac-signature`** — `HmacSignatureMiddleware` for signed server-to-server REST requests and webhooks. `X-Signature` (HMAC-SHA256 of `timestamp.body`), `X-Timestamp` replay window, `X-Key-Id` multi-key rotation. `HmacSecretProviderInterface` + `ArrayHmacSecretProvider`. Constant-time comparison via `Crypto::equals`.
- **`better-route/br-single-use-token`** — `SingleUseTokenMiddleware` for auth codes, magic links, password-reset/email-confirmation tokens. Stores: `WpdbSingleUseTokenStore` (atomic SQL `UPDATE … WHERE used = 0`), `WpCacheSingleUseTokenStore`, `ArraySingleUseTokenStore`. Fixes auth-code TOCTOU by reserving BEFORE the handler runs.
- **`better-route/br-network-security`** — `TrustedProxyClientIpResolver` (replacement for the legacy `ClientIpResolver`), `IpAllowlistMiddleware`, `CidrMatcher`. Requires `REMOTE_ADDR` to live inside the configured trusted-proxy CIDR set before honoring `X-Forwarded-For` / `CF-Connecting-IP`. Pin webhook callbacks to issuer CIDRs (Stripe, GitHub, Cloudflare).
- **`better-route/br-crypto`** — `Crypto` and `CryptoEncoding` helpers — `Crypto::token` / `Crypto::tokenHex` for CSPRNG tokens, `Crypto::base64UrlEncode/Decode` for URL-safe base64 (PKCE / state / nonce), and `Crypto::equals` for constant-time comparison of tokens / HMACs.

### Updated skills

- **`better-route/br-auth-middleware`** — bumped tested-version to 0.6.0; documents the RS256/ES256 path via `BearerTokenAuthMiddleware` + `JwtBearerTokenVerifierAdapter` + `Rs256JwksJwtVerifier` and cross-links to `br-jwks-jwt-auth` and `br-hmac-signature`. Removed the "library ships HS256 only" caveat.
- **`better-route/br-error-contract`** — bumped tested-version to 0.6.0; covers the opt-in OAuth RFC 6749 error format via `->meta(['error_format' => 'oauth_rfc6749'])` and `OAuthErrorNormalizer`. Default better-route envelope unchanged.
- **`better-route/br-install-and-migrate`** — bumped tested-version to 0.6.0; adds the 0.6.0 changes contributors must adopt (new auth/network primitives, OAuth error format opt-in, `TrustedProxyClientIpResolver` migration from the legacy `ClientIpResolver`).
- **`better-route/br-rate-limiting`** — bumped tested-version to 0.6.0; documents the `clientIpResolver` constructor parameter accepting a `ClientIpResolverInterface` and cross-links to `br-network-security`.

### Repo / docs

- **OpenAI Agent SDK manifests** — every new and updated better-route skill ships an `agents/openai.yaml` (display_name / short_description / default_prompt) for direct consumption by the OpenAI Agent SDK runtime alongside the existing Anthropic Skill format.
- `better-route/README.md` updated — added Network and Crypto / primitives sections, listed all 0.6.0 skills.

## 2026-05-01

### New domains

- **`jet-engine/`** — JetEngine extension-point skills. See [`jet-engine/README.md`](jet-engine/README.md).

### New skills

- **`better-route/br-atomic-idempotency`** — better-route 0.5.0 `AtomicIdempotencyMiddleware` for high-side-effect write endpoints (payment / order / subscription / account) where concurrent duplicate execution must be prevented. Reserves the key BEFORE the handler runs.
- **`better-route/br-audit-enrichment`** — better-route 0.5.0 `AuditEnricherMiddleware` + `AuditMiddleware` audit-attribute merging. Adds auth provider/user/subject, hashed Idempotency-Key, optional client IP, and static fields without modifying handlers.
- **`better-route/br-cors-public-client`** — better-route 0.5.0 `CorsMiddleware` + `CorsPolicy` + `Router::options()` for browser/mobile clients that need credentialed cross-origin requests with `Authorization`, `Idempotency-Key`, etc.
- **`better-route/br-owned-resource-guards`** — better-route 0.5.0 `OwnershipGuardMiddleware` and `OwnedResourcePolicy::currentUserOwns()` for routes / Resource DSL endpoints where the authenticated user may only access their own object.
- **`jet-engine/je-dynamic-visibility-condition`** — register a custom JetEngine Dynamic Visibility condition (`Conditions\Base` subclass + `jet-engine/modules/dynamic-visibility/conditions/register`).
- **`jet-engine/je-listings-callback`** — register a custom JetEngine Listings callback (per-field transform for the Dynamic Field widget). Both registration paths covered, with the critical "callback identifier must be a real callable string" rule.
- **`jet-engine/je-query-builder-custom-type`** — register a custom Query type for JetEngine's Query Builder (runtime + editor halves), including JE 3.8+ MCP exposure and the frontend query inspector hookup.
- **`woocommerce/wc-stripe-add-payment-method`** — the fragile My Account payment-methods + add-payment-method flows of the WooCommerce Stripe Gateway (templates, Payment Element/UPE, SetupIntent, saved cards, Subscriptions change-payment-method compatibility).
- **`woocommerce/wcm-data-model-subscriptions-link`** — WooCommerce Memberships storage and relationship map (CPTs, statuses, plan/user-membership meta keys, rule storage, profile-field storage, the Subscriptions-linked membership relation).
- **`woocommerce/wcs-data-model-switching-gifting`** — WooCommerce Subscriptions data model + switcher + gifting reference (order types, product type slugs, schedule/date keys, switch cart data, switch order data, WCS Gifting recipient storage).

### Updated skills

- **`better-route/br-idempotency`** — cross-linked to the new `br-atomic-idempotency` skill, bumped tested-version to 0.5.0, clarified that classic `IdempotencyMiddleware` does NOT prevent concurrent double execution (use atomic for that).
- **`better-route/br-routes`** — better-route 0.5.0 cross-references (`Router::options()` for preflight, ownership guards link).
- **`better-route/br-rate-limiting`** — note that v0.5.0 `RateLimitMiddleware` wraps array handler responses into `Response` so rate-limit headers survive even when the handler returns plain data.
- **`woocommerce/wcs-subscription-hooks`** — added a "Storage facts agents must not guess" section (subscription order type, product type slugs, scheduled-action group, prop meta keys, related-order meta) and "Customer action guardrails" (status / payment-method / switch actions, ownership and capability checks).
- **`woocommerce/wcm-membership-hooks`** — additional source-refs and tightened hook coverage around membership-Subscriptions linking.
- **`woocommerce/wc-rest-api-v4`** — verified-route catalog expansion and additional hook-prefix examples.
- **`woocommerce/wc-payment-gateway`** — minor source-ref / wording tightening.
- **YAML frontmatter normalization** across 13 skills (`bd-attribute`, `bd-security`, `br-auth-middleware`, `br-error-contract`, `br-etag-cache`, `br-openapi`, `br-resource-policy`, `br-write-schema`, `wp-plugin-cron`, `wp-plugin-hooks`, `wp-plugin-options-storage`, `wp-plugin-rewrite-rules`, `wp-abilities-api`) — `description: >` block converted to inline form for parser consistency. No content change.

### Repo / docs

- Repository structure section in the root README is now a domain table (not a flat skill list); each domain folder has its own `README.md` with the skill table for that domain.
- Added this `CHANGELOG.md`.
