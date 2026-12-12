---
name: lw-migration-backup-restore
description: >-
  Plan and verify LW Migration .wpress backups, restores and site-to-site transfers on WordPress. Use for wp lw-migration export, import, browse, backup-dir, schedules, encrypted archives, safety backups, pairing, push and pull. Excludes LearnDash course imports.
metadata:
  wp-skills-author: "Soczó Kristóf"
  wp-skills-contact: "mailto:lonsdale201@hotmail.com"
  wp-skills-plugin: "lw-migration"
  wp-skills-plugin-version-tested: "1.0.3"
  wp-skills-wp-version-tested: "7.2"
  wp-skills-php-min: "8.0"
  wp-skills-last-updated: "2026-12-12"
---

# LW Migration backups and restores

For LW Migration 1.0.3 on WordPress 6.6+ and PHP 8.0+. Identify the source, receiving site, single-site or network scope, allowed downtime and rollback files. Keep backup archives outside public downloads and source control. Database exports can contain credentials and personal data.

## Inspect without changing the site

```bash
wp lw-migration backup-dir show
wp lw-migration list --format=json
wp lw-migration schedule list --format=json
wp lw-migration destination list --format=json
```

Record free space for the archive, staging, current database safety copy and unpacked files. Check the listing's source column. The plugin also recognizes backups from another backup folder. Keep an independent copy of the destination files and database before a restore.

## Build and inspect a backup

For a database-focused rehearsal on a disposable single site, use:

```bash
wp lw-migration export --exclude-media --exclude-themes --exclude-plugins --exclude-muplugins --compression=gzip --exclude-email-replace
wp lw-migration list --format=json
wp lw-migration browse "$archive" --format=json
```

Set `archive` to the exact returned filename. The exclusions skip the named components. Other content files can remain. Check for `database.sql` and inspect package metadata. For a full backup review exclusions again and include the components needed for recovery. Verify e-mail replacement policy explicitly when changing hosts. Disable outbound mail and integrations on test copies.

For encryption use `--password-file` with a protected file outside the web root. Archive filenames remain visible to browse. Never place passwords in a command line. Extract only into an empty private directory with `wp lw-migration extract "$archive" --dir="$private_dir"`. Confirm recoverability by restoring a copy.

## Restore with a rollback point

1. Confirm the receiving URL, archive identity and component list. In the admin preview inspect **What gets replaced**. Treat unknown facts from foreign archives as unknown. For multisite check the site mapping and `--site-url` in the installed command help before continuing.
2. Pause writes, especially orders. Run the following only on the approved target with a named importing administrator. Leave interactive confirmation enabled.

```bash
wp lw-migration import "$archive" --user="$admin" --safety-backup
```

3. Review address replacement and checksum output. The default safety backup covers the previous **database**. Keep file rollback material separately. Without `--user` the current login is not carried over.
4. Sign in again, check home and site URLs, sample serialized settings, media, permalinks, active plugins and scheduled jobs. Verify a known record changed back. Retain the pre-import archive until acceptance.

A WordPress 7.2 single-site rehearsal used the gzip export above. Browse listed `package.json`, `database.sql` and auxiliary files. After changing a test option, importing restored its earlier value and produced a separate `pre-import-*.wpress`. This covers local database recovery only.

## Moving between sites

- Pair two single sites with `link create-code --user=...` on the granting side, restricting `--allow` to the intended direction. Use `wp lw-migration link add --user=...` with the hidden prompt on the other side. The code is single-use for 15 minutes. Check `link list` and remove obsolete links.
- **Push** replaces content on the remote site. **Pull** replaces it locally. Verify the destination and safety backup before confirming. Test with staging copies first.
- A stopped browser upload can be cancelled on its card. Version 1.0.2 changed upload handling for hosts rejecting binary request bodies with 406. Inspect failed requests and job state before retrying.
- For an interrupted backup folder move inspect both folders and choose `backup-dir move --finish` or `--undo` after verification. For a missed schedule inspect `schedule log <id>`. Running `schedule run --due` starts work. Exit 2 indicates contention and exit 1 indicates failure.

## Sources

[Release usage and multisite rules](https://github.com/lwplugins/lw-migration/blob/v1.0.3/README.md), [release notes](https://github.com/lwplugins/lw-migration/blob/v1.0.3/CHANGELOG.md).
