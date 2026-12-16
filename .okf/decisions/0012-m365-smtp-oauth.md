---
type: Decision
title: Microsoft 365 SMTP with OAuth
description: XOAUTH2 client-credentials for Microsoft 365 SMTP.
tags:
  - mail
  - smtp
  - oauth
timestamp: "2026-11-13T00:00:00Z"
sources:
  - id: adr-0012
    resource: "https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/adr/0012-m365-smtp-oauth.md"
    title: "ADR 0012"
---

# Overview

Microsoft 365 turns SMTP AUTH Basic off by default at the end of 2026, so v1 adds SMTP XOAUTH2 with client credentials via PHPMailer's `OAuthTokenProvider`, keeping PHPMailer as the only transport. The token endpoint `login.microsoftonline.com` is contacted only when `smtp_auth_method` is `m365_oauth`; Graph `sendMail` and Google OAuth were rejected.[^adr-0012]

[^adr-0012]: [ADR 0012](https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/adr/0012-m365-smtp-oauth.md)
