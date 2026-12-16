---
type: Reference
title: wp-plugin-template facts
description: Verified template conventions (v1.4.0, block tooling from v1.5.0, guardrails from v1.6.0) that shape the plugin design.
tags:
  - template
  - tooling
timestamp: "2026-11-25T00:00:00Z"
sources:
  - id: plan
    resource: "https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/implementation-plan.md#template-mapping"
    title: "Implementation plan: Template mapping"
  - id: composer
    resource: "https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/composer.json"
    title: "Composer scripts"
  - id: npm
    resource: "https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/package.json"
    title: "Node scripts"
  - id: testing
    resource: "https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/agents/testing.md"
    title: "Testing guide"
  - id: ci
    resource: "https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/.github/workflows/ci.yml"
    title: "Continuous integration"
  - id: release
    resource: "https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/scripts/build-release.sh"
    title: "Release build"
  - id: phpunit
    resource: "https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/phpunit-integration.xml.dist"
    title: "Integration test configuration"
  - id: ignored
    resource: "https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/scripts/check-ignored-sources.sh"
    title: "Ignored source checks"
  - id: seams
    resource: "https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/scripts/check-test-seams.sh"
    title: "Test seam checks"
  - id: push
    resource: "https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/.husky/pre-push"
    title: "Pre-push hook"
  - id: blocks
    resource: "https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/adr/0006-wp-scripts-block-build.md"
    title: "Block build decision"
  - id: core-notes
    resource: "https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/agents/wordpress-facts.md"
    title: "WordPress facts"
  - id: history
    resource: "/log.md"
    title: "Form Builder knowledge log"
---

# Overview

Facts verified while orienting on the scaffold (slug `jp-form-builder`, namespace `JayPee\FormBuilder`).

1. PHP >= 8.0 (composer platform 8.0.30), WP >= 6.4, tested up to 7.1; wp-env core 7.1.4 on PHP 8.5; Node 22.13+.[^plan]
2. Flat `includes/class-*.php` loaded by explicit `require_once`; no PSR-4 for plugin code, Composer autoload covers vendor only.[^plan]
3. PHPCS WordPress standard; `composer lint` = phpcs + check-test-seams + check-i18n + check-hook-names + check-ignored-sources + check-code-rules (from v1.6.0). Hooks start with `jp_form_builder_`, exist in core, or are in `scripts/hook-allowlist.txt`. With `CI=true` in the shell, check-hook-names fails without WordPress sources; local commits run with `env -u CI` or with wp-env started.[^plan][^composer]
4. Tests: PHPUnit 9 unit (namespace stubs), wp-env integration (`WP_UnitTestCase`, MockPHPMailer), Playwright E2E. Done criterion `OK (N tests, M assertions)`, exit 0.[^plan]
5. Release via `scripts/build-release.sh` (composer no-dev, php-scoper prefix `JayPee\FormBuilder\Vendor`, zip). Scoper `exclude-functions /.*/` is safe only while bundled packages declare no global functions. `build/` is wiped, so wp-scripts must not output there.[^plan][^release]
6. Plugin Update Checker points at github.com/jaypee-solutions/jp-form-builder.[^plan]
7. No JS build/lint in the template. jp-catalog-suite ships buildless blocks, `uninstall.php`, `docs/adr` + `.okf`; German is formal "Sie" in `de_DE.po`, byte-identical `de_DE_formal.po`.[^plan]
8. CI: lint + unit in a `composer:2` container; integration job with wp-env + E2E; build job zips. Workflows, scripts and lint config are template-owned.[^plan]
9. From v1.5.0 the `uses_blocks=true` variant adds `@wordpress/scripts` (build, `lint:js`, `lint:css`, `eslint.config.mjs`), raises the floor to WordPress 6.6 and copies `templates/` into release ZIPs.[^blocks][^npm][^release]
10. `copier update` resolved "in favour of the template" drops local additions to template-owned files: the APM entries in `.gitignore` (`apm_modules/`, `HANDOFF.md`) had to be restored.
11. Since v1.6.0 `phpunit-integration.xml.dist` writes no `.phpunit.result.cache`.[^phpunit]
12. Since v1.6.0 the main checkout's wp-env ports derive from the package name (jp-form-builder: see `docs/agents/testing.md`), so the foreign site on 8888 no longer collides and no `WP_ENV_PORT` workaround is needed.[^testing][^history]
13. Since v1.6.0 the template lints all of `src/`, ships `eslint.config.mjs` with `import/core-modules` (this plugin keeps its longer list) and runs `test:js` in CI when `tests/js/` exists.[^npm][^ci]
14. Since v1.6.0 the template anchors build outputs (`/blocks/`) and `check-ignored-sources.sh` fails lint on ignored files in `includes/`, `src/`, `templates/`, `tests/`.[^ignored]
15. wp-env pins `WP_HOME`/`WP_SITEURL`, so integration tests cannot change the site URL through the `home` option; use the `home_url`/`network_home_url` filters instead.[^core-notes]
16. Since v1.6.0 `scripts/release-paths.txt` (ships; includes `uninstall.php` and `admin`) and `scripts/release-dev-only.txt` drive `build-release.sh`, and `verify-release-zip.sh` checks every ZIP in CI and before release upload. `i18n:pot` excludes only the release staging paths, so `admin/build` is scanned.[^release][^ci][^npm]
17. A second wp-scripts entry (`src/admin` → `admin/build/`) serves the settings page, and `npm run test:js` (Node's built-in test runner) checks the JS ports of the Field-key rule and the phone normaliser against fixtures shared with PHPUnit.[^npm]
18. The GitHub repo's ruleset protects `main` (pull request required, no approvals or status checks required, no force-push or deletion): every change, including release bumps, goes through a PR; tags are pushed directly. The pre-push hook runs `composer test`. A new repo gets Dependabot security updates that fail on transitive dev-toolchain packages; shipped runtime packages have no advisories (`npm audit --omit=dev`).[^push]
19. v1.6.0 adds `CODING_STANDARDS.md` (this plugin's rules under "Project rules"), `docs/agents/implementer.md`, `docs/agents/wordpress-facts.md`, the `test_locales` question (`de_DE`: core pack installed on env start, `.po` compiled before integration/E2E) and `withUserLocale` for German E2E. `check-test-seams.sh` flags `new` on plugin classes in integration tests unless the line says `// test-seam: <reason>`.[^history][^seams]

[^plan]: [Implementation plan: Template mapping](https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/implementation-plan.md#template-mapping)
[^composer]: [Composer scripts](https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/composer.json)
[^npm]: [Node scripts](https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/package.json)
[^testing]: [Testing guide](https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/agents/testing.md)
[^ci]: [Continuous integration](https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/.github/workflows/ci.yml)
[^release]: [Release build](https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/scripts/build-release.sh)
[^phpunit]: [Integration test configuration](https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/phpunit-integration.xml.dist)
[^ignored]: [Ignored source checks](https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/scripts/check-ignored-sources.sh)
[^seams]: [Test seam checks](https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/scripts/check-test-seams.sh)
[^push]: [Pre-push hook](https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/.husky/pre-push)
[^blocks]: [Block build decision](https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/adr/0006-wp-scripts-block-build.md)
[^core-notes]: [WordPress facts](https://github.com/jaypee-solutions/jp-form-builder/blob/f060fe778cd64ec588a12db210c466b9687d4efe/docs/agents/wordpress-facts.md)
[^history]: [Form Builder knowledge log](../log.md)

