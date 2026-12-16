---
type: Decision
title: Drop the Address Field
description: Composite Address removed in 2.0.0; Street, Postcode, City and Country are separate Fields.
tags:
  - forms
  - fields
  - breaking-change
timestamp: "2026-11-25T00:00:00Z"
sources:
  - id: adr-0020
    resource: "https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/adr/0020-drop-address-field.md"
    title: "ADR 0020"
---

# Overview

With Layout blocks ([ADR 0017](0017-layout-blocks-in-forms.md)) editors arrange Street, Postcode, City and Country themselves, and the composite Address Field fixed that order and layout. Address is removed in 2.0.0. Street and City are Text Fields; Postcode and Country are Fields of their own (see [ADR 0019](0019-postcode-follows-nearest-country-field.md) for the Postcode rule). There is no migration, deprecation or shim: no production site used a Form yet, so saved test Forms lose their address block (the parser ignores unknown block types). The multi-part Field values only Address produced, and the rule that a preselected Country does not count as filled, are removed with it. Country is a Select-like Field for Conditions (*is*, *is not*, *is one of*).[^adr-0020]

[^adr-0020]: [ADR 0020](https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/adr/0020-drop-address-field.md)
