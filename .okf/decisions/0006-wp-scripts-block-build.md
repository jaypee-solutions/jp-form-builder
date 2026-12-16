---
type: Decision
title: Block build with @wordpress/scripts
description: wp-scripts builds src/blocks into gitignored blocks/; WordPress 6.6 minimum.
tags:
  - blocks
  - build
  - template
timestamp: "2026-11-13T00:00:00Z"
sources:
  - id: adr-0006
    resource: "https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/adr/0006-wp-scripts-block-build.md"
    title: "ADR 0006"
---

# Overview

`@wordpress/scripts` builds `src/blocks` into gitignored `blocks/`, delivered through the template's optional `uses_blocks` Copier question instead of local edits to template-owned files. Its JSX output needs `react-jsx-runtime`, so the block variant and this plugin require WordPress 6.6.[^adr-0006]

[^adr-0006]: [ADR 0006](https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/adr/0006-wp-scripts-block-build.md)
