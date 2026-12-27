---
title: Deployment
description: Build, verify, and publish Example Docs on GitHub Pages with strict CLI checks and zero-drift stub synchronization.
summary: Step-by-step workflow for deploying this starter with GitHub Actions, verifying Markdown twins and byte-exact API files, and keeping vector shards in sync.
sources:
  - {title: "Configuration", url: "/configuration/"}
  - {title: "Command reference", url: "/reference/"}
---
# Deployment

This starter deploys with GitHub Actions using the classic GitHub Pages builder image (`actions/jekyll-build-pages`). No custom Jekyll plugins are required. Read [Configuration](/configuration/) for site keys and the [Command reference](/reference/) for CLI documentation.

## Repository setup

1. Open **Settings > Pages** in your GitHub repository and set **Source** to **GitHub Actions**.
2. Set `url` (and `baseurl` if hosted under a project path) in `_config.yml`.
3. Update `.well-known/security.txt` with your issue tracker or security contact URI and an expiration date at least six months ahead.

## Local verification

Before pushing changes, synchronize generated stubs and run the build checks:

```sh
bundle exec modootoday-stubs . --twins --records --pwa --write
bundle exec modootoday-stubs . --search-vectors --write
bundle exec modootoday-stubs . --agent-skill --write
bundle exec jekyll build
bundle exec modootoday-check . _site --twins --byte-exact=api
bundle exec modootoday-stubs . --search-vectors --check
```

> [!IMPORTANT]
> Keep `include-hidden-files: true` in `.github/workflows/pages.yml` so dot-prefixed `.well-known/` files are uploaded with the Pages artifact.

## Automated checks

On every pull request and push to `main`, `.github/workflows/pages.yml` verifies the signature and SHA-256 checksum of the pinned CLI tarball, builds the site, runs `modootoday-check` against `_site`, and checks search vector shard freshness. Pull requests are checked without deploying.
