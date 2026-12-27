---
title: Command reference
description: The example command-line tool, one entry per command with its signature, what it does and the version that added it.
summary: Command-line signatures and architecture overview for the Example Docs static site, covering initialization, builds, local serving, and plugin installation.
sources:
  - {title: "Guide", url: "/guide/"}
  - {title: "Plugins directory", url: "/plugins/"}
  - {title: "API reference", url: "/api/"}
layout: reference
members:
  - {name: init, signature: "example init [DIR]", text: "Creates a new site in `DIR`, or in the current folder.", since: "1.0"}
  - {name: build, signature: "example build [--drafts]", text: "Builds the site into `_site`.", since: "1.0"}
  - {name: serve, signature: "example serve [--port N]", text: "Builds and serves the site, rebuilding on change.", since: "1.2"}
  - {name: add, signature: "example add NAME", text: "Adds a plugin from the [plugin directory](/plugins/).", since: "2.0"}
---
Run any command with `--help` for its full options. See the [Guide](/guide/) for authoring conventions, the [API reference](/api/) for machine-readable endpoints, and [Search](/search/) to jump directly to any command.

## Architecture

<img src="/assets/images/discovery-architecture.svg" alt="Architecture diagram showing one static Example Docs site serving human readers, static data feeds, and machine agent discovery endpoints" width="960" height="360">

Every command emits static artifacts only—no database or runtime server is required to serve HTML pages, offline PWA caches, feeds, or `.well-known/` discovery files.
