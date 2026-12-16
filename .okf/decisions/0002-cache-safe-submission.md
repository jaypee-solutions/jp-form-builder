---
type: Decision
title: Cache-safe submission without nonce
description: Public nonce-less REST submit; token and Turnstile load on first interaction.
tags:
  - rest
  - caching
  - privacy
timestamp: "2026-11-13T00:00:00Z"
sources:
  - id: adr-0002
    resource: "https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/adr/0002-cache-safe-submission.md"
    title: "ADR 0002"
---

# Overview

Submissions use a public REST route without a nonce, so cached pages never carry a stale nonce. view.js fetches the signed fill-time token and renders Turnstile only on the form's first interaction, which keeps cached page views free of PHP requests and Cloudflare contact. Without JS a noscript notice is shown.[^adr-0002]

[^adr-0002]: [ADR 0002](https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/adr/0002-cache-safe-submission.md)
