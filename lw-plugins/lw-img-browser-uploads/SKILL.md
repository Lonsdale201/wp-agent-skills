---
name: lw-img-browser-uploads
description: >-
  Diagnose LW Image browser processing on WordPress 7.2 when PNG or JPEG exclusions, WebP or AVIF thumbnails, attachment MIME, image_output_format, sideload or finalize responses disagree. Use for lw-img upload regressions and mixed-format Media Library entries.
metadata:
  wp-skills-author: "Soczó Kristóf"
  wp-skills-contact: "mailto:lonsdale201@hotmail.com"
  wp-skills-plugin: "lw-img"
  wp-skills-plugin-version-tested: "2.0.7"
  wp-skills-wp-version-tested: "7.2"
  wp-skills-php-min: "8.0"
  wp-skills-last-updated: "2026-12-12"
---

# LW Image browser uploads

Use this for a new upload via Media → Add New. For jobs, credits, backups, restore and CLI operations see [LW Image operations](../lw-img-operations-integration/SKILL.md).

## Establish the path

1. Record WP, browser, editor support, LW Image version and the active optimizer. The plugin requires WordPress 6.6 and PHP 8.0. The client-processing helper arrived in WordPress 7.1. Its presence alone cannot tell you which path the screen used.
2. Watch Network for the initial `POST /wp-json/wp/v2/media`, then `/{id}/sideload` requests under that route and `/{id}/finalize`. A classic upload is a separate control. Use distinct filenames on every retry.
3. Inspect the **initial** response for `mime_type`, `source_url` and `image_output_format`. Save status codes and the attachment ID. A later GET or finalize response can have a null format even after successful conversion.

## Explain the result

- `UploadInterceptor` handles the main file. Check API configuration, automatic conversion, selected MIME types, byte limits and wildcard rules before looking at the browser. A larger result can leave the original in place.
- Since 2.0.6, `OutputFormatMap::map()` considers the filename passed to `image_editor_output_format`. It preserves the incoming mapping for a known kept file or a file the detector keeps. An unnamed lookup cannot prove an exclusion failed.
- `ClientSubsizeFormat` records swaps during this request. On `rest_prepare_attachment` it fills an existing **null** format field for that swapped WebP or AVIF file. It leaves another filter's non-null value alone. A native WebP upload does not establish a swap.
- A browser can build sizes from the file originally selected. Do not separately optimize each sideload. Check finalization before investigating missing smart crops.

## Reproduce with two fresh uploads

Use the same PNG under two names, one matching an exclude rule such as `*skipimg*`. On a disposable site with automatic WebP enabled, verify the rule persisted before uploading. Use a provider fixture or account for credits and external processing.

| WordPress 7.2 and LW Image 2.0.7 | Initial MIME | Initial format | Main file and seven sizes |
|---|---|---|---|
| Excluded PNG | image/png | null | PNG |
| Eligible PNG, simulated smaller WebP response | image/webp | image/webp | WebP |

These results used a real browser with a 1200 × 820 source. The optimizer HTTP response was simulated. Live service quality and AVIF require separate checks.

Compare `get_post_mime_type()`, `get_attached_file()` and each `wp_get_attachment_metadata( $id )['sizes']` entry with the corresponding bytes using `wp_get_image_mime()`. Check original backups before any repair. If a mismatch predates 2.0.6, retry a fresh upload on the current release. An update does not establish that existing files were repaired.

## Sources

[2.0.7 upload classes](https://github.com/lwplugins/lw-img/tree/v2.0.7/includes/Upload) and [2.0.6 fixes](https://github.com/lwplugins/lw-img/blob/v2.0.7/CHANGELOG.md).
