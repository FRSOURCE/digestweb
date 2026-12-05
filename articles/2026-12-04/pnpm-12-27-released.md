---
layout: article
title: 'pnpm 12.27 Adds gh-release Protocol and Security Fixes'
description: 'The latest pnpm release introduces the gh-release protocol for direct GitHub asset installation and updates bundled dependencies.'
photo: 'https://opengraph.githubassets.com/2e75158272080d41f313690b60297a8748be0847595a07045816f35d24497576/pnpm/pnpm/releases/tag/v12.27.0'
original_url: https://github.com/pnpm/pnpm/releases/tag/v12.27.0
source_name: 'pnpm Releases'
source_author: ''
tags: [tooling, release, node-package-manager]
significance: 2
---

## Summary & Key Takeaways

- Added gh-release protocol for installing CLI tools directly from GitHub releases.
- Expanded aqua protocol support for gzip and tar.xz archives.
- Added .exe extensions to bin files on Windows to help Cargo and rustc run commands.
- Updated bundled node-gyp with tar 8 to fix security advisories.
- Enforced stricter package naming for tarball and git dependencies.

## Our Commentary

Pulling CLI tools straight via GitHub release protocols is wild. I love watching package managers slowly evolve into full-blown operating system package distributors. Whether that's a good thing is probably up for debate.
