---
title: Configuration
short_id: config
description: Reference for site identity, terminal preset, strict security, hybrid search, PWA, and agent discovery keys in _config.yml.
summary: Every site-level option used by Example Docs under _config.yml, grouped by appearance, search, offline support, security, and records.
sources:
  - {title: "Guide", url: "/guide/"}
  - {title: "Deployment", url: "/deployment/"}
---
# Configuration

Site behavior is configured in `_config.yml` with standard Jekyll keys and the `modootoday:` block. Return to the [Guide](/guide/) for Markdown authoring syntax or review [Deployment](/deployment/) for automated verification.

## Core settings

| Key | Value | Role |
|---|---|---|
| `preset` | `terminal` | Applies monospace headings, crisp borders, and a wider code measure. |
| `languages` | `[en, ko, ja]` | Enables root English pages plus `ko/` and `ja/` trees with a header switcher. |
| `csp` | `strict` | Loads theme scripts as external files with zero inline scripts. |
| `schema.strict` | `true` | Promotes nested schema.org JSON-LD validation problems to build errors. |
| `include` | `[.well-known]` | Publishes RFC 9116 `security.txt`, API catalog, agent card, MCP, and TDMRep files. |

## Search, offline, and print

- **`search: {palette: true, hybrid: true}`** enables the command-palette modal and deterministic semantic vector search backed by `search-vec.json`.
- **`pwa: {enabled: true, short_name: "Example Docs"}`** generates the web app manifest and service worker stubs for offline reading.
- **`print: true`** activates clean A4 and Letter print stylesheets.
- **`og_image`** declares the local `1200x630` social share card under `/assets/images/og.webp` with explicit `alt`, `width`, and `height`.

## Discovery and records

```yaml
# [!code start:10]
# [!code title:_config.yml]
# [!code word:code_annotations]
modootoday:
  code_run: true
  code_annotations: true # [!code ++]
  code_line_numbers: true
  link_preview: true
  doc_reading_time: true
  page_actions: {open_in: [claude, chatgpt, perplexity]} # [!code highlight]
  webmcp: true
  agent_skill: true
  # [!code collapse:Show config]
  records:
    plugins: {title: name, description: summary, facts: [category, version, tags], body: readme}
  # [!code collapse:end]
```

When you add or edit an entry in `_data/plugins.json`, regenerate the detail stubs and vector shard before committing. See the [Plugins](/plugins/) directory and [API reference](/api/) to inspect how the data maps to pages and `/api/plugins.json`.
