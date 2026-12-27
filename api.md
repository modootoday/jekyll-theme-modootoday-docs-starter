---
title: API reference
description: The read-only JSON API of the plugin directory, with the files it publishes and one entry per endpoint.
summary: Static read-only JSON catalog published byte for byte at /api/plugins.json, verified on every build without dynamic server code.
sources:
  - {title: "Plugins directory", url: "/plugins/"}
  - {title: "Command reference", url: "/reference/"}
layout: reference
permalink: /api/
sidebar: true
packages_title: Files
members:
  - {name: "plugins.json", group: "Endpoints", signature: "GET /api/plugins.json", text: "Every plugin, as `{slug, url}`, in directory order."}
  - {name: "slug", group: "Fields", signature: "slug: String", text: "The plugin's key, also the last part of its page URL."}
  - {name: "url", group: "Fields", signature: "url: String", text: "The path of the plugin's page on this site."}
packages:
  - {name: "api/plugins.json", version: "1", text: "The plugin index, published byte for byte.", url: "/api/plugins.json"}
---
The sidebar groups the reference by `group:`; the table lists the files the API publishes. Pair this catalog with the [Plugins](/plugins/) directory and the [Guide](/guide/) for end-to-end static publishing.

> [!TIP]
> The index is a static file verified with `--byte-exact=api`, so it can be cached aggressively at any CDN edge.
