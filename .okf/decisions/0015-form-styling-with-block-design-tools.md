---
type: Decision
title: Form styling with block design tools
description: Style variations, block supports, Field colours and widths on the Form block; site-wide via Global Styles.
tags:
  - blocks
  - styling
timestamp: "2026-11-17T00:00:00Z"
sources:
  - id: adr-0015
    resource: "https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/adr/0015-form-styling-with-block-design-tools.md"
    title: "ADR 0015"
---

# Overview

Styling belongs to the Form block that places a Form on a page, with site-wide defaults in Site Editor → Styles → Blocks → Form. It uses six block style variations (Standard, Soft, Underlined, Rounded, Card, Liquid Glass), the core colour, typography, spacing and border supports, Field colours and border attributes, and per-Field widths. All values reach the markup as `--jpfb-*` CSS custom properties that theme.json `settings.custom` can also set; Field controls are class-qualified so theme or wp-admin input rules cannot restyle only some of them, and the Form post stays content only.[^adr-0015]

[^adr-0015]: [ADR 0015](https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/adr/0015-form-styling-with-block-design-tools.md)
