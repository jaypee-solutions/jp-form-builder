---
type: Reference
title: WordPress 7.1.4 core behaviours
description: Verified core behaviours behind the REST and block designs.
tags:
  - wordpress
  - rest
  - blocks
timestamp: "2026-11-13T00:00:00Z"
sources:
  - id: adr-0001
    resource: "https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/adr/0001-forms-as-locked-cpt.md"
    title: "ADR 0001"
  - id: adr-0002
    resource: "https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/adr/0002-cache-safe-submission.md"
    title: "ADR 0002"
  - id: wp-mail
    resource: "https://core.trac.wordpress.org/browser/tags/7.1/src/wp-includes/pluggable.php"
    title: "WordPress 7.1: wp_mail"
  - id: core-notes
    resource: "https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/agents/wordpress-facts.md"
    title: "WordPress facts"
  - id: plan
    resource: "https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/implementation-plan.md#template-mapping"
    title: "Implementation plan: Template mapping"
---

# Overview

1. `rest_cookie_check_errors()` with no nonce calls `wp_set_current_user( 0 )` and treats the request as unauthenticated. A public REST submit needs no nonce and never goes stale behind a page cache.[^adr-0002][^core-notes]
2. `WP_REST_Posts_Controller::check_read_permission()` makes any `publish` post of a `show_in_rest` type readable anonymously. A non-public CPT still needs a custom REST controller to hide content.[^adr-0001][^core-notes]
3. `register_block_script_handle()` calls `wp_set_script_translations( $handle, $textdomain )` without a path, so bundled `languages/*.json` need an explicit call with `PLUGIN_DIR . 'languages'`. `parse_blocks()` omits attributes left at defaults, so defaults must be merged from `block.json`.[^plan]
4. `wp_mail()` resets `Body` and `AltBody` before `phpmailer_init`, so a plugin only sets `AltBody` for its own mail. The default sender is `wordpress@` + the `network_home_url()` host with a leading `www.` removed; `wp_mail_from` runs before `wp_mail_from_name`.[^wp-mail][^core-notes]
5. A `pre_wp_mail` short-circuit skips `phpmailer_init` and fires no `wp_mail_failed`; failures it causes must be logged by the caller. With an `AltBody`, PHPMailer sends `multipart/alternative`, so tests assert the HTML part in the sent MIME body, not `ContentType === 'text/html'`.[^wp-mail][^core-notes]
6. Hooks bind to object instances: a second `new Mailer()` that is not hooked never sees `phpmailer_init` or `wp_mail_failed`, so plugin mail goes through the one instance `Plugin::init()` registers.[^core-notes]
7. The block editor drops unknown keys from block editor settings, so plugin data for block scripts goes in an inline script on `enqueue_block_editor_assets`. A block's `style` CSS is only emitted by wp-scripts when the block's `index.js` imports it.[^core-notes]
8. `menu_page_url()` returns an empty string during `admin-post.php` requests (no admin menu is built there), so admin-post handlers must redirect to `admin_url( 'edit.php?post_type=…&page=…' )` instead.[^core-notes]
9. `register_post_type()` fills every label that is not passed with the Post labels ("Add Post", "Post published.", "No posts found."), and list-screen bulk notices come from the separate `bulk_post_updated_messages` filter; a custom post type needs the full label set plus that filter.[^core-notes]

[^adr-0001]: [ADR 0001](https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/adr/0001-forms-as-locked-cpt.md)
[^adr-0002]: [ADR 0002](https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/adr/0002-cache-safe-submission.md)
[^wp-mail]: [WordPress 7.1: wp_mail](https://core.trac.wordpress.org/browser/tags/7.1/src/wp-includes/pluggable.php)
[^core-notes]: [WordPress facts](https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/agents/wordpress-facts.md)
[^plan]: [Implementation plan: Template mapping](https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/implementation-plan.md#template-mapping)

