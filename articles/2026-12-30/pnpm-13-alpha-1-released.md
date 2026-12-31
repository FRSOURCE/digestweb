---
layout: article
title: 'pnpm v13 Alpha 1 Released'
description: 'The first alpha for pnpm 13 introduces experimental security scanning, stricter alias overrides, and removes legacy workspace settings.'
photo: 'https://opengraph.githubassets.com/a1cb59e6c8b9139a6d3a4083971ca122d574a0c35aee667777eae3f3bc40ff5b/pnpm/pnpm/releases/tag/v13.0.0-alpha.1'
original_url: https://github.com/pnpm/pnpm/releases/tag/v13.0.0-alpha.1
source_name: 'pnpm Releases'
source_author: ''
tags: [nodejs, tooling, release]
significance: 3
---

## Summary & Key Takeaways

- Adds experimental security scanner support compatible with Bun's Security Scanner API.
- Changes override behavior to correctly target packages installed under npm: aliases.
- Removes legacy recursiveInstall workspace settings, enforcing stricter validation.
- Fails frozen lockfile installs if Git conflict markers are detected.
- Updates CLI execution requirements for `pnnx --shell-mode`.

## Our Commentary

Alpha releases always feel like a peek into a slightly chaotic future. We love seeing pnpm aggressively tackle supply-chain security with native scanner APIs, but breaking changes to workspace settings mean migration won't be entirely painless.
