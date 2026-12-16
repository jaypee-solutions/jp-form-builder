---
type: Decision
title: Update checker as documented outbound exception
description: PUC polls the user's own GitHub repo; M365 token endpoint only when configured.
tags:
  - updates
  - privacy
timestamp: "2026-11-13T00:00:00Z"
sources:
  - id: adr-0007
    resource: "https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/adr/0007-update-checker-exception.md"
    title: "ADR 0007"
---

# Overview

The template's Plugin Update Checker keeps polling the user's own GitHub repo; it is the only unconditional outbound request beyond Turnstile and SMTP. The Microsoft token endpoint is a second, configuration-dependent exception ([ADR 0012](0012-m365-smtp-oauth.md)).[^adr-0007]

[^adr-0007]: [ADR 0007](https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/adr/0007-update-checker-exception.md)
