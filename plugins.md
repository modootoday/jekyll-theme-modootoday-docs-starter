---
title: Plugins
description: Five example plugin records from _data/plugins.json, each with its own generated detail page.
summary: Record-driven plugin directory built from structured JSON data, linked to the byte-exact API index at /api/plugins.json.
sources:
  - {title: "API reference", url: "/api/"}
  - {title: "Command reference", url: "/reference/"}
layout: integrations
records: plugins
filter_text: true
---
# Plugins

Every card links to a page that `modootoday-stubs . --records --write` generated from one record of `_data/plugins.json`. An index of them, `api/plugins.json`, is published byte for byte (`modootoday-check --byte-exact=api` proves it). See the [API reference](/api/) for field definitions.
