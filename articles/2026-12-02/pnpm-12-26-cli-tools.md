---
layout: article
title: 'pnpm 12.26 Adds Direct CLI Tool Installation'
description: 'The latest pnpm release lets you install command-line tools like ripgrep and GitHub CLI directly from publishers.'
photo: 'https://opengraph.githubassets.com/80eeaac2d2679ac8a28beb712cff4629397e317a044665b9ef203fcbe6ffd78b/pnpm/pnpm/releases/tag/v12.26.0'
original_url: https://github.com/pnpm/pnpm/releases/tag/v12.26.0
source_name: 'pnpm Releases'
source_author: ''
tags: [tooling, nodejs, release]
significance: 2
---

## Summary & Key Takeaways

- Installs command-line tools like jq and GitHub CLI straight from publisher archives.
- Adds sideEffectsCache.key configurations to isolate builds targeting different runtimes.
- Separates supportedArchitectures lists for lockfile coverage and local downloads.
- Strips control characters from registry metadata during pnpm view.

## Our Commentary

Pulling CLI tools directly through package managers blurs the line between project dependencies and system setup in a fascinating way. We are moving toward environments that bootstrap themselves entirely from a lockfile.
