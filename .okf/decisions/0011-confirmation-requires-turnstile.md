---
type: Decision
title: Confirmation mail requires Turnstile
description: Confirmation only with Turnstile, one per address per hour.
tags:
  - mail
  - spam
timestamp: "2026-11-13T00:00:00Z"
sources:
  - id: adr-0011
    resource: "https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/adr/0011-confirmation-requires-turnstile.md"
    title: "ADR 0011"
---

# Overview

Because the Confirmation goes to a Submitter-chosen address, it can be abused for mail bombing. It is available only while Turnstile is configured and is throttled to one per address per hour via a hashed-address transient.[^adr-0011]

[^adr-0011]: [ADR 0011](https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/adr/0011-confirmation-requires-turnstile.md)
