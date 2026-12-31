---
layout: article
title: 'pnpm 10.34.11 Security Update'
description: 'A security patch for pnpm v10 fixes environment variable leakage in .npmrc files and guards against crafted tarball attacks.'
photo: 'https://opengraph.githubassets.com/8f6694195eff01a9ca802d5507d76cdadf6f188f4da59887a7e0874c810c4457/pnpm/pnpm/releases/tag/v10.34.11'
original_url: https://github.com/pnpm/pnpm/releases/tag/v10.34.11
source_name: 'pnpm Releases'
source_author: ''
tags: [nodejs, tooling, release]
significance: 2
---

## Summary & Key Takeaways

- Blocks JSON escapes and section headers in .npmrc files to prevent environment variable leaks.
- Fixes virtual store directory collision issues between URL, Git, and local path dependencies.
- Rejects malformed tarballs with invalid entry sizes or PAX record lengths.
- Updates semver to prevent excessive CPU usage on complex version ranges.
- Resolves concurrent execution hanging issues in workspace runs.

## Our Commentary

The `.npmrc` environment leak vulnerability is terrifyingly subtle. We take configuration files for granted, making these kinds of hardening patches exceptionally important.
