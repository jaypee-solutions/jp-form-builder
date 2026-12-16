---
type: Decision
title: Layout blocks in Forms
description: Core Columns and Group blocks hold Fields in a Form; rendered by core with Fields slotted in.
tags:
  - forms
  - blocks
  - layout
timestamp: "2026-11-24T00:00:00Z"
sources:
  - id: adr-0017
    resource: "https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/adr/0017-layout-blocks-in-forms.md"
    title: "ADR 0017"
---

# Overview

Core Columns, Column and Group blocks (including Row, Stack and Grid) may sit in a Form and in a Conditional group, nested in each other, and hold Fields and pass-through blocks; Conditional groups stay top-level. Core renders the layout block and `pre_render_block` slots the plugin's Field markup into it. Flow containers reuse the Field grid. Validation, conditions, mails and Field keys see Fields at any depth in document order.[^adr-0017]

[^adr-0017]: [ADR 0017](https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/adr/0017-layout-blocks-in-forms.md)
