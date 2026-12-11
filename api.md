---
title: API reference
description: The read-only JSON API of the plugin directory, with the files it publishes and one entry per endpoint.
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
# API reference

The sidebar groups the reference by `group:`; the table lists the files the API publishes.

> [!TIP]
> The index is a static file, so it is cached like any other page of the site.
