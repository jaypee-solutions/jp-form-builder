---
type: Decision
title: No entry storage in v1
description: Submissions are mailed, not stored.
tags:
  - privacy
  - mail
timestamp: "2026-11-13T00:00:00Z"
sources:
  - id: adr-0008
    resource: "https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/adr/0008-no-entry-storage.md"
    title: "ADR 0008"
---

# Overview

v1 stores no Submissions, so a mail failure loses the Submission and the failure log keeps redacted errors only. The Confirmation echoes no submitted content, and Backups hold Forms and non-secret settings, never Submissions.[^adr-0008]

[^adr-0008]: [ADR 0008](https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/adr/0008-no-entry-storage.md)
