---
type: Reference
title: Deployment and tooling facts
description: Facts from the client deployment repos and upstream tooling that constrain plugin defaults.
tags:
  - deployment
  - mail
  - blocks
timestamp: "2026-11-13T00:00:00Z"
sources:
  - id: jsx
    resource: "https://make.wordpress.org/core/2024/06/06/jsx-in-wordpress-6-6"
    title: "JSX in WordPress 6.6"
  - id: gutenberg
    resource: "https://github.com/WordPress/gutenberg/issues/62202"
    title: "Gutenberg issue 62202"
  - id: exchange
    resource: "https://techcommunity.microsoft.com/blog/exchange/updated-exchange-online-smtp-auth-basic-authentication-deprecation-timeline/4489835"
    title: "Exchange Online SMTP AUTH Basic authentication timeline"
  - id: block-template
    resource: "wp-plugin-template-blocks repository: template/package.json.jinja and template/{{plugin_slug}}.php.jinja"
    title: "Block template package and plugin header"
  - id: mail-dns
    resource: "deploy-schlemmer-maul-com repository: __main__.py"
    title: "Mail DNS records"
  - id: topology
    resource: "deploy-hetzner-infra repository: docs/adr/ADR-022-cluster-topology.md"
    title: "Cluster topology"
  - id: dns
    resource: "deploy-hetzner-infra repository: docs/adr/ADR-009-dns-provider.md"
    title: "DNS provider"
  - id: wpml
    resource: "jp-catalog-suite repository: wpml-config.xml"
    title: "WPML configuration"
  - id: deploy-review
    resource: "Deployment repositories reviewed for the Form Builder deployment and tooling facts"
    title: "Deployment repository review"
---

# Overview

1. `@wordpress/scripts` 28+ compiles JSX to the `react-jsx-runtime` script, which WordPress registers only from 6.6. The template's `uses_blocks` variant ships `@wordpress/scripts` ^37.1 but still declares `Requires at least: 6.4`, so blocks fail to register on 6.4/6.5.[^jsx][^gutenberg][^block-template]
2. Exchange Online disables SMTP AUTH Basic authentication by default for existing tenants at the end of December 2026; tenants created later have it unavailable; the final removal date follows in the second half of 2027.[^exchange]
3. `schlemmer-maul.com` mail is hosted on Microsoft 365 (Microsoft DKIM CNAMEs in its deploy repo). No SMTP host settings were found in any deploy repo.[^mail-dns][^deploy-review]
4. The planned multi-customer platform (`deploy-hetzner-infra`) is k0s on Hetzner with a Hetzner load balancer, Traefik ingress, Varnish and `wordpress:php8.3-apache`; DNS is on Cloudflare. `REMOTE_ADDR` there is an in-cluster address, not the visitor.[^topology][^dns]
5. No multisite, no content staging/promotion workflow and no per-site plugin inventory were found in the deploy repos. The platform's `test` stack is infrastructure-only.[^deploy-review]
6. The sibling plugin jp-catalog-suite ships `wpml-config.xml`, so WPML is in use on at least one client site.[^wpml]

[^jsx]: [JSX in WordPress 6.6](https://make.wordpress.org/core/2024/06/06/jsx-in-wordpress-6-6)
[^gutenberg]: [Gutenberg issue 62202](https://github.com/WordPress/gutenberg/issues/62202)
[^exchange]: [Exchange Online SMTP AUTH Basic authentication timeline](https://techcommunity.microsoft.com/blog/exchange/updated-exchange-online-smtp-auth-basic-authentication-deprecation-timeline/4489835)
[^block-template]: wp-plugin-template-blocks repository: template/package.json.jinja and template/{{plugin_slug}}.php.jinja
[^mail-dns]: deploy-schlemmer-maul-com repository: __main__.py
[^topology]: deploy-hetzner-infra repository: docs/adr/ADR-022-cluster-topology.md
[^dns]: deploy-hetzner-infra repository: docs/adr/ADR-009-dns-provider.md
[^wpml]: jp-catalog-suite repository: wpml-config.xml
[^deploy-review]: Deployment repositories reviewed for the Form Builder deployment and tooling facts
