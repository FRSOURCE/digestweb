---
layout: article
title: 'pnpm 11.29.2 Security and Patch Release'
description: 'pnpm 11.29.2 adds support for new Node.js release keys, revokes compromised ones, and fixes dependency vulnerabilities.'
photo: 'https://opengraph.githubassets.com/c499b8b0fd46e36f6c2e654dd7afc33b5d11c51d90347caa39ca3070b697a46f/pnpm/pnpm/releases/tag/v11.29.2'
original_url: https://github.com/pnpm/pnpm/releases/tag/v11.29.2
source_name: 'pnpm Releases'
source_author: ''
tags: [nodejs, tooling, release]
significance: 2
---

## Summary & Key Takeaways

- Revokes trust in a compromised Node.js release key from December 2026.
- Adds verification for newly issued Node.js release keys.
- Upgrades embedded `tar` and `minimatch` packages to patch known vulnerabilities.
- Fixes engineStrict checks for projects using pinned runtime dependencies.
- Reduces memory consumption during dependency resolution in large workspaces.

## Our Commentary

Security maintenance in package managers is exhausting work, and this release shows just how fragile upstream signing keys can be. Glad to see quick patches for the tar and minimatch issues.
