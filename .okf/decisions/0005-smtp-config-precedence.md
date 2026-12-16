---
type: Decision
title: SMTP config precedence and secret storage
description: Constants beat option beats default; encrypted stored secrets.
tags:
  - smtp
  - secrets
  - settings
timestamp: "2026-11-13T00:00:00Z"
sources:
  - id: adr-0005
    resource: "https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/adr/0005-smtp-config-precedence.md"
    title: "ADR 0005"
---

# Overview

Constants beat the option beats the default, and constants lock the UI field. Stored secrets are sodium-encrypted with a key derived from `wp_salt('secure_auth')`; a salt rotation requires re-entry, and the settings page says so. Secrets are never printed and SMTP debug output is never enabled.[^adr-0005]

[^adr-0005]: [ADR 0005](https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/adr/0005-smtp-config-precedence.md)
