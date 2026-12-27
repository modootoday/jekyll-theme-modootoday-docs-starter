---
title: Guide
description: Alerts, status badges, tables, code blocks, and the static publishing pipeline.
summary: How plain GitHub Markdown pages turn into styled callouts, status badges, accessible tables, Markdown twins, and verified static outputs without custom Jekyll plugins.
sources:
  - {title: "Command reference", url: "/reference/"}
  - {title: "API reference", url: "/api/"}
  - {title: "Configuration guide", url: "/configuration/"}
---
# Guide

Every page in this starter is plain GitHub Markdown styled by the theme. Use the [Command reference](/reference/) for CLI flags, the [API reference](/api/) for the static JSON catalog, and the [Configuration guide](/configuration/) for site settings.

## Publishing pipeline

<img src="/assets/images/docs-pipeline.svg" alt="Four-stage documentation pipeline from plain Markdown source files through stub generation and GitHub Pages build to HTML, Markdown twins, llms.txt corpora, and JSON endpoints" width="960" height="360">

Source pages stay single-source: running `modootoday-stubs` keeps Markdown twins, record detail pages, offline PWA files, and vector shards synchronized before the GitHub Pages build runs.

## Alerts

> [!NOTE]
> Use note alerts for helpful context that supports the surrounding section.

> [!TIP]
> Use tip alerts for shortcuts, verification commands, or recommended workflows.

> [!IMPORTANT]
> Use important alerts for requirements readers must satisfy before deploying.

> [!WARNING]
> Use warning alerts for configuration mismatches or breaking changes.

> [!CAUTION]
> Use caution alerts for destructive commands or irreversible actions.

## Status badges

Status: `status:available`

Other supported labels include `status:partial` and `status:planned` for roadmap or feature tables.

## Tables

| Option | Default | Purpose |
|---|---|---|
| `badges` | `true` | Renders inline `status:*` code spans as accessible badges. |
| `csp` | `strict` | Serves theme scripts as external files with zero inline scripts. |
| `print` | `true` | Enables print-friendly stylesheets for A4 and Letter output. |
| `doc_reading_time` | `true` | Shows an estimated reading time under each document title. |

## Code blocks

```sh
echo "<b>code is left alone</b>"
```

When `code_run: true` is enabled, compatible snippets expose a copy and run toolbar while keeping the underlying Markdown clean.

## Next steps

- Review [Configuration](/configuration/) to tune presets, languages, PWA settings, and strict validation flags.
- Follow [Deployment](/deployment/) to ship through GitHub Actions with signature-verified CLI checks.
- Browse the [Plugins](/plugins/) directory to see record-driven detail pages generated from `_data/plugins.json`.
