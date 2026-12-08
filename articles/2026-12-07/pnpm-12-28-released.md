---
layout: article
title: 'pnpm 12.28 Released with Global Tooling and Security Fix'
description: 'The latest pnpm release includes global tool installations via aqua, enhanced peer dependency progress output, and a critical JSON stack overflow fix.'
photo: 'https://opengraph.githubassets.com/dae9174054f2a767c4108f205e7a85e076ef698dd78094c70581e9bef8d2fa04/pnpm/pnpm/releases/tag/v12.28.0'
original_url: https://github.com/pnpm/pnpm/releases/tag/v12.28.0
source_name: 'pnpm Releases'
source_author: ''
tags: [nodejs, tooling, release]
significance: 2
---

## Summary & Key Takeaways

- Adds global tool installation support using `aqua:` and `gh-release:` prefixes.
- Fixes a critical stack overflow vulnerability in JSON parsing (RUSTSEC-2026-0650).
- Introduces deprecation warnings for multiple configuration settings ahead of pnpm 13.
- Displays clearer progress output during peer dependency resolution in large workspaces.
- Adds the `versioning.publishedPrivatePackages` setting for changelog management.

## Our Commentary

We love seeing package managers lean into direct ecosystem linking, and dropping `aqua` right into global installs feels like a massive win for workflow ergonomics. Plus, getting a stack overflow patch just reminds us why keeping our tooling updated is a non-negotiable chore.
