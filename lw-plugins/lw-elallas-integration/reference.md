# lw-elallas-integration — reference

Withdrawal and guarantee integration points of **Elállás for WooCommerce** (`elallas-for-woo` 1.2.1, `LightweightPlugins\Elallas`). Integrate by consuming these hooks / reading these tables — never by editing the plugin.

## Guarantee and notice hooks

These apply to guarantee display. Keep the withdrawal eligibility decision separate.

| Hook | Arguments in order | Use |
|---|---|---|
| `elallas_compliance_boot` | none | Action after compliance bootstrap |
| `elallas_compliance_applies_to_product` | result, product | Product scope |
| `elallas_compliance_is_b2b` | boolean, context | Notice-specific B2B classification |
| `elallas_compliance_email_ids` | email IDs | Customer messages |
| `elallas_checkout_block_anchors` | selectors | Checkout placement |
| `elallas_notice_visible`, `elallas_garan_checkout_visible` | visible, context, order | Placement visibility |
| `elallas_notice_language` | language code, context | Localized notice |
| `elallas_notice_link_url`, `elallas_notice_image_url` | official URL, language code | Notice resources |
| `elallas_garan_data` | data, product ID, variation ID | Resolve variation-specific label data |
| `elallas_garan_allow_half_years` | boolean | Duration policy |
| `elallas_garan_cart_priority` | priority | Cart placement |

Except for the boot action, these are filters. Return the original value outside your intended context.

## Withdrawal hooks

| Hook | Type | Signature | Fires / purpose | Source |
|---|---|---|---|---|
| `elallas_boot` | action | `($plugin)` | After the plugin boots — wire your integration here | Plugin.php |
| `elallas_is_order_eligible` | filter | `(bool $eligible, \WC_Order $order)` | Final gate on whether an order may start a withdrawal | EligibilityChecker.php |
| `elallas_deadline_days` | filter | `(int $days, \WC_Order $order)` | The withdrawal window in days (default `deadline_days` option = 14) | EligibilityChecker.php |
| `elallas_is_order_b2b` | filter | `(bool $is_b2b, \WC_Order $order)` | B2B/B2C classification (default: company OR VAT present) | B2BDetector.php |
| `elallas_resolve_order_number` | filter | `(int $order_id, string $number)` | Resolve a customer-entered/display order number to a WooCommerce order ID; return `0` to fall through | Woo/OrderAdapter.php |
| `elallas_delivery_date` | filter | `(mixed $delivery, \WC_Order $order)` | Delivery date used as a deadline basis | Woo/OrderAdapter.php |
| `elallas_case_created` | action | `(int $case_id, int $order_id)` | A withdrawal case was created (status `received`) | Domain/CaseService.php |
| `elallas_case_confirmed` | action | `(int $case_id)` | Customer confirmed (two-step); status now `auto_confirmed` or `manual_review` | Domain/CaseService.php |
| `elallas_case_status_changed` | action | `(int $case_id, string $old_status, string $new_status, string $message)` | Any status transition (admin/system), optionally with a customer-visible admin note | Domain/CaseService.php |
| `elallas_invoicing_case_created` | action | `(int $case_id, int $order_id)` | Invoicing-integration entry point | Integrations/Invoicing.php |
| `elallas_pdf_html` | filter | `(string $html, array $context)` | Withdrawal PDF HTML before dompdf render | Pdf/PdfRenderer.php |

It also fires the standard WooCommerce email hooks (`woocommerce_email_header` / `woocommerce_email_footer` / `_footer_text`) and uses WPML/Polylang runtime string translation for admin-entered customer-facing strings.

## Order number resolution

`OrderAdapter::get_order_by_number()` resolves the order number the customer sees and types. In 1.2.1 the order-details button uses `$order->get_order_number()`, and the identify prefill keeps prefixes/suffixes instead of casting to an integer.

Resolution order:

1. `elallas_resolve_order_number` filter (`0` means unresolved / fall through).
2. WooCommerce Sequential Order Numbers Pro/free helpers: `wc_seq_order_number_pro()` or `wc_seq_order_number()` with `find_order_by_order_number()`.
3. Native WooCommerce order ID fallback by stripping non-digits.

Compatibility rule: if another order-numbering plugin is present, hook `elallas_resolve_order_number`; do not rely on `absint( $number )` anywhere customer input is involved.

## Case lifecycle (CaseStatus)

Values (`includes/Models/CaseStatus.php`) — validate with `CaseStatus::is_valid()`, label with `CaseStatus::label()`:

```
received          # created
auto_confirmed    # confirmed while deadline is 'within'
manual_review     # confirmed while deadline is expired/unknown
accepted          # admin
rejected          # admin
awaiting_return   # admin — waiting for goods back
goods_received    # admin
refund_pending    # admin — refund due
closed            # admin — terminal
cancelled         # admin/customer — terminal
```

Flow: `received` → (`auto_confirmed` | `manual_review`) → admin moves to any of `accepted`/`rejected`/`awaiting_return`/`goods_received`/`refund_pending`/`closed`/`cancelled`. `DeadlineStatus` (separate, `includes/Models/DeadlineStatus.php`): `within` / `expired` / `unknown`.

`elallas_case_status_changed` passes a fourth `$message` argument. The admin case detail form can populate it as a note sent to the customer in the status-update e-mail. REST and LW Site Manager status updates currently do not pass this message, so integrations must tolerate an empty string.

## Order meta the plugin writes (read-only for integrators)

Set in `CaseService::update_order_meta()` (CaseService.php). Read to discover cases from an order; do not write these yourself.

| Meta key | Value |
|---|---|
| `_lw_elallas_has_case` | `'yes'` once a case exists |
| `_lw_elallas_case_ids` | array of case IDs (ints) |
| `_lw_elallas_deadline_status` | `within` / `expired` / `unknown` |

## Custom tables (schema from includes/Database/Schema.php)

All prefixed `{$wpdb->prefix}lw_elallas_`. `case_id` is a row id in `..._cases`, **not** a post id.

### `lw_elallas_cases` (Schema.php)
`id`, `case_number` (UNIQUE), `order_id`, `order_number`, `customer_id`, `customer_email_hash` CHAR(64), `customer_email_encrypted` TEXT, `status` (default `received`), `withdrawal_type` (`full`/…), `submitted_at`, `confirmed_at`, `deadline_status` (default `unknown`), `order_created_at`, `order_completed_at`, `delivery_date`, `ip_hash`, `user_agent_hash`, `source_url`, `language`, `assigned_admin_id`, `customer_note` TEXT, `bank_account_encrypted` TEXT, `created_at`, `updated_at`. Keys on `order_id`, `customer_id`, `status`, `deadline_status`.

**Privacy:** email, bank account, IP and user-agent are **hashed/encrypted at rest** — there is no plaintext email column (`customer_email_hash` + `customer_email_encrypted`). Don't expect to `SELECT` a readable email; go through the plugin's data layer if it exposes decryption, or match on the hash.

### `lw_elallas_case_items` (Schema.php)
`id`, `case_id`, `order_item_id`, `product_id`, `variation_id`, `product_name_snapshot`, `sku_snapshot`, `qty_ordered`, `qty_withdrawn`, `line_total_snapshot` DECIMAL(19,4), `tax_total_snapshot`, `eligibility_flag` (default `eligible`), `eligibility_note`. Snapshots are captured at case creation — they don't change if the product later changes.

### `lw_elallas_events` (audit log, Schema.php)
`id`, `case_id`, `event_type` (e.g. `case_created`, `case_confirmed`, `status_changed`), `actor_type` (`system`/`admin`/`customer`), `actor_id`, `message` TEXT, `metadata_json` LONGTEXT, `created_at`. Every lifecycle step logs a row here (`EventRepository::log`).

### `lw_elallas_documents` (Schema.php)
`id`, `case_id`, `document_type` (default `withdrawal_statement`), `file_path`, `file_hash` CHAR(64), `token`, `created_at`.

## Product/category/tag withdrawal exceptions

Configured through product meta and product-category/product-tag term meta:

| Meta key | Scope | Value |
|---|---|---|
| `_lw_elallas_excluded` | product, `product_cat`, `product_tag` | `'yes'` / `'no'` |
| `_lw_elallas_exclusion_reason` | product, `product_cat`, `product_tag` | `unsealed`, `custom`, `digital`, `service`, `hygiene`, `perishable`, `sealed`, or `''` |

Resolution: product meta wins first, then `ProductExclusion::taxonomy_exclusion()` checks `product_cat` and `product_tag` term meta. Matching items are written into `lw_elallas_case_items` with `eligibility_flag = 'excepted'` and the reason label in `eligibility_note`.

Important: an exception flag does not auto-block submission. It marks the item/case for manual review and powers admin/e-mail warnings.

## LW Site Manager abilities (category `elallas`)

Registered in `includes/SiteManager/Integration.php` on `lw_site_manager_register_categories` + `lw_site_manager_register_abilities`, with a fallback direct registration on `wp_abilities_api_init` (priority 20) so the abilities exist even if Site Manager's own hooks didn't fire:

- `elallas/get-case`
- `elallas/list-cases`
- `elallas/update-case-status`
- `elallas/get-audit-log`

Prefer these (via LW Site Manager / the WP Abilities API — see `lw-site-manager-overview`, `wp-abilities-api`) over direct table access when you need to read or drive cases programmatically.

`elallas/update-case-status` accepts `case_id` and `status` only. It drives `Domain\CaseService::change_status()` but does not currently expose the customer-visible status message.

## Multilingual behavior

The multilingual integration is centralized in `includes/Integrations/Multilingual.php`:

- Registers option strings `legal_declaration`, `legal_confirmation`, `button_label`, `confirm_label`, `email_customer_extra` under context `elallas-for-woo`.
- Translates output via `Multilingual::translate_option_string()` / `translate_string()`; output paths should not print raw option values.
- Resolves translated page IDs via `Multilingual::object_id()`, so `[elallas_button]`, the order button and asset loading target the translated withdrawal page.
- Stores the submission language using the WPML/Polylang language code where available, falling back to locale.
- Switches WPML language while rendering customer confirmation e-mails, status e-mails and PDFs; admin notification switches to the default shop language.

`wpml-config.xml` intentionally declares only:

- `_lw_elallas_excluded` and `_lw_elallas_exclusion_reason` product/term meta as `copy`.
- The `[elallas_button]` `label` shortcode attribute as translatable.

Do not add the admin-entered option strings as WPML `<admin-texts>` in another compatibility layer; they are runtime-registered so WPML and Polylang share the same output path and background renders can switch language explicitly.

## WooCommerce logging

`Support\Logger` writes to WooCommerce logs with source `elallas-for-woo`.

- `error` / `warning` are always written.
- `notice` / `info` / `debug` require the `logging_enabled` option.
- Context is scrubbed for common PII keys (`email`, `customer_email`, `ip`, `user_agent`, `name`, `bank_account`, `customer_note`, etc.).

Use IDs and status values in integration logs; never pass plaintext customer data into the logger context.

## Built-in eligibility (so your `elallas_is_order_eligible` filter composes correctly)

From `EligibilityChecker::check()` (EligibilityChecker.php), an order is denied by default when any of these hold — your filter runs last and can only be trusted to *narrow* if you `&&` your condition:

- Order status not in `eligible_statuses` option (default `['processing','completed']`).
- An open case already exists for the order.
- A logged-in user is acting on an order that isn't theirs (guests must match the order email).
- Deadline `expired` AND `expired_handling` option = `'block'` (otherwise expiry only flags manual review, never hard-blocks).

## Detection & requirements

- `defined( 'ELALLAS_FOR_WOO_VERSION' )` — active check (constant `'1.2.1'`, `elallas-for-woo.php`).
- Namespace `LightweightPlugins\Elallas`; requires WooCommerce 8.0+, PHP 8.0+, WP 6.4+.
- HPOS-safe — hooks hand you a `\WC_Order`; use getters, not post meta.
