---
type: Decision
title: Stale cached forms validate against their revision
description: Cached markup carries a content hash; the server validates against the matching revision.
tags:
  - caching
  - forms
timestamp: "2026-11-13T00:00:00Z"
sources:
  - id: adr-0014
    resource: "https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/adr/0014-stale-markup-revision-validation.md"
    title: "ADR 0014"
---

# Overview

Because full-page caches serve old Form markup after an edit, the embed renders a content hash (`data-rev`) and the server validates against the Fields of the matching current or recent revision. Mail settings always come from the current Form; an unknown hash returns 409 asking the visitor to reload.[^adr-0014]

[^adr-0014]: [ADR 0014](https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/adr/0014-stale-markup-revision-validation.md)
