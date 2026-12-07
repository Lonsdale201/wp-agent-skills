# Translation update integrations

The candidate adds helpers in wp-includes/update.php for a stable update identity
and deferred translation selection. Read this when implementing an update manager;
ordinary translation calls do not need a migration.

- wp_get_translation_update_id($update) derives an ID from type, slug, language
  and version. Equivalent array/object data gives the same ID; a new version
  gives another identity. Do not use a plugin slug alone as the selection key.
- wp_get_translation_updates_by_id($updates = null) keys updates by this ID.
  Without an explicit list it uses the site's available translation updates.
- `wp_get_deferred_translation_updates($updates = null)` reads the stored
  selections. Passing a list restricts the result to matching update IDs.
- wp_is_translation_update_deferred($update, $deferred_updates = null) checks the
  corresponding ID, optionally against a supplied list.
- wp_set_deferred_translation_updates($updates) replaces the stored selection;
  an empty list removes it. Preserve other selections when applying a partial
  UI change, and enforce the updater's capability/nonce contract.

In the admin update flow, `wp_process_translation_update_selection()` takes the
IDs displayed on the form and the IDs selected. If none of the displayed IDs
are still available, it returns `false` and leaves the selection intact. A mixed
submission processes the current IDs and ignores stale ones. Unchecking every
current row returns an empty array and defers those rows. Current deferrals
outside the form are preserved.
Background updates normally skip deferred packs. Explicit installs can proceed;
`Language_Pack_Upgrader` clears the matching deferral after success.

For update badges, `wp_get_update_data()['counts']['translations']` reports the
number of available packs for a user with update capabilities.

This state is not evidence that an update was installed or that package delivery
succeeded. Verify installed translation files and the update result separately.
On multisite, inspect the site-option/network scope used by the exact candidate.

Check identity and deferred matching with synthetic data before changing stored
update selections.

## Sources

- [Official core source](https://github.com/WordPress/wordpress-develop)
- Verified source: wp-includes/update.php, wp-admin/update-core.php.
