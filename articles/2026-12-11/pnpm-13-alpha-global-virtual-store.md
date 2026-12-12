---
layout: article
title: 'pnpm 13 Alpha Drops Native Shims & New Lockfile Format'
description: 'pnpm 13 alpha introduces a global virtual store, v13 lockfile format, and drops separate executable distribution.'
photo: 'https://opengraph.githubassets.com/5269661119e23a1c9629f5e44196505908407d15e00f1e3c6d473a2a2f833d7a/pnpm/pnpm/releases/tag/v13.0.0-alpha.0'
original_url: https://github.com/pnpm/pnpm/releases/tag/v13.0.0-alpha.0
source_name: 'pnpm Releases'
source_author: ''
tags: [build-tools, tooling, release]
significance: 3
---

## Summary & Key Takeaways

- The first pnpm 13 prerelease shifts virtualStoreType to global by default.
- Introduces the new v13 lockfile format and automatically converts older versions.
- Drops the separate @pnpm/exe package in favor of standard native shims.
- Restricts peer dependencies to project-level or explicit workspace roots.

## Our Commentary

Changing how lockfiles and virtual stores behave is always going to break someone's CI pipeline on a Tuesday. Still, cleaning up old execution scripts feels overdue.
