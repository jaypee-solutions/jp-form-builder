---
okf_version: "0.3"
title: Form Builder knowledge
description: Consult these decisions and references when developing or maintaining the JayPee Solutions Form Builder WordPress plugin.
license: GPL-2.0-or-later
---

# Form Builder knowledge

## Decisions

* [Forms are a locked custom post type](decisions/0001-forms-as-locked-cpt.md) - Forms stored as non-public CPT posts, admin-only by default.
* [Cache-safe submission without nonce](decisions/0002-cache-safe-submission.md) - Public nonce-less REST submit; token and Turnstile load on first interaction.
* [Spam pipeline order](decisions/0003-spam-pipeline.md) - Ordered checks so floods never trigger outbound calls; proxy-aware rate limit.
* [Lightweight phone normaliser](decisions/0004-lightweight-phone-normalizer.md) - Own E.164 normaliser instead of libphonenumber.
* [SMTP config precedence and secret storage](decisions/0005-smtp-config-precedence.md) - Constants beat option beats default; encrypted stored secrets.
* [Block build with @wordpress/scripts](decisions/0006-wp-scripts-block-build.md) - wp-scripts builds src/blocks into gitignored blocks/; WordPress 6.6 minimum.
* [Update checker as documented outbound exception](decisions/0007-update-checker-exception.md) - PUC polls the user's own GitHub repo; M365 token endpoint only when configured.
* [No entry storage in v1](decisions/0008-no-entry-storage.md) - Submissions are mailed, not stored.
* [Form backup, restore and clean uninstall](decisions/0009-form-backup-restore-and-clean-uninstall.md) - Uninstall removes all data incl. forms; JSON backup and restore offered instead of retention.
* [HTML mail with full templating](decisions/0010-html-mail-templating.md) - HTML multipart mail; layout, site defaults and per-form Body templates edited in the admin.
* [Confirmation mail requires Turnstile](decisions/0011-confirmation-requires-turnstile.md) - Confirmation only with Turnstile, one per address per hour.
* [Microsoft 365 SMTP with OAuth](decisions/0012-m365-smtp-oauth.md) - XOAUTH2 client-credentials for Microsoft 365 SMTP.
* [Per-language forms and REST locale](decisions/0013-per-language-forms-rest-locale.md) - REST switches to the page locale; one Form per language.
* [Stale cached forms validate against their revision](decisions/0014-stale-markup-revision-validation.md) - Cached markup carries a content hash; the server validates against the matching revision.
* [Form styling with block design tools](decisions/0015-form-styling-with-block-design-tools.md) - Style variations, block supports, Field colours and widths on the Form block; site-wide via Global Styles.
* [Conditional groups](decisions/0016-conditional-groups.md) - A group block shown only while a condition on an earlier Field holds; evaluated on the server.
* [Layout blocks in Forms](decisions/0017-layout-blocks-in-forms.md) - Core Columns and Group blocks hold Fields in a Form; rendered by core with Fields slotted in.
* [Date field](decisions/0018-date-field.md) - Text input plus native picker behind an icon; Date offsets resolved on the server in the site timezone.
* [Postcode follows the nearest Country field](decisions/0019-postcode-follows-nearest-country-field.md) - Postcode validates against the nearest Country Field in document order, else Germany (5 digits).
* [Drop the Address Field](decisions/0020-drop-address-field.md) - Composite Address removed in 2.0.0; Street, Postcode, City and Country are separate Fields.

## References

* [Deployment and tooling facts](references/deployment-and-tooling-facts.md) - Facts from the client deployment repos and upstream tooling that constrain plugin defaults.
* [Domain language](references/domain-language.md) - Canonical terms for forms, sending, mail appearance and backups.
* [libphonenumber evaluation](references/phone-library-evaluation.md) - Measured size, license and compatibility of giggsey/libphonenumber-for-php.
* [wp-plugin-template facts](references/template-facts.md) - Verified template conventions (v1.4.0, block tooling from v1.5.0, guardrails from v1.6.0) that shape the plugin design.
* [WordPress 7.1.4 core behaviours](references/wordpress-core-facts.md) - Verified core behaviours behind the REST and block designs.
