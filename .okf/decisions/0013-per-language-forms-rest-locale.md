---
type: Decision
title: Per-language forms and REST locale
description: REST switches to the page locale; one Form per language.
tags:
  - i18n
  - rest
timestamp: "2026-11-13T00:00:00Z"
sources:
  - id: adr-0013
    resource: "https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/adr/0013-per-language-forms-rest-locale.md"
    title: "ADR 0013"
---

# Overview

REST responses and mails use the locale of the page that embeds the Form, passed as `data-locale` and accepted only if installed. Multilingual sites build one Form per language; WPML/Polylang integration is deferred.[^adr-0013]

[^adr-0013]: [ADR 0013](https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/adr/0013-per-language-forms-rest-locale.md)
