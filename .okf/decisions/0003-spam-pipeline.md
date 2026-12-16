---
type: Decision
title: Spam pipeline order
description: Ordered checks so floods never trigger outbound calls; proxy-aware rate limit.
tags:
  - spam
  - turnstile
  - privacy
timestamp: "2026-11-13T00:00:00Z"
sources:
  - id: adr-0003
    resource: "https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/adr/0003-spam-pipeline.md"
    title: "ADR 0003"
---

# Overview

Checks run in the order size, form, rate limit, honeypot, token, Turnstile, validation, so floods never cause outbound calls; Turnstile fails closed. The rate limit counts every attempt (10 per 600 s) per HMAC-hashed client IP, taken from `X-Forwarded-For` behind trusted proxy CIDRs, with a settings notice when proxies look untrusted. Without Turnstile keys, forms run on the remaining checks.[^adr-0003]

[^adr-0003]: [ADR 0003](https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/adr/0003-spam-pipeline.md)
