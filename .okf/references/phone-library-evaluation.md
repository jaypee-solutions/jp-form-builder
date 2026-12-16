---
type: Reference
title: libphonenumber evaluation
description: Measured size, license and compatibility of giggsey/libphonenumber-for-php.
tags:
  - phone
  - dependencies
timestamp: "2026-11-13T00:00:00Z"
sources:
  - id: adr-0004
    resource: "https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/adr/0004-lightweight-phone-normalizer.md"
    title: "ADR 0004"
---

# Overview

Measured 2026-11-13.

- `giggsey/libphonenumber-for-php-lite` 9.0.43: 2.6 MB, 521 files.[^adr-0004]
- Full `libphonenumber-for-php`: 21 MB, 1107 files.[^adr-0004]
- License Apache-2.0 (GPL-compatible).[^adr-0004]
- Both require PHP ^8.1; the template minimum is 8.0.[^adr-0004]
- Both require `symfony/polyfill-mbstring`, which declares global functions that conflict with `scoper.inc.php`'s `exclude-functions /.*/`.[^adr-0004]

Outcome: own lightweight normaliser (DE/AT/CH national forms, E.164 output).[^adr-0004]

[^adr-0004]: [ADR 0004](https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/adr/0004-lightweight-phone-normalizer.md)

