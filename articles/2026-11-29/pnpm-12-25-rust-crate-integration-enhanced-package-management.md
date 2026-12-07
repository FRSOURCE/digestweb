---
layout: article
title: 'pnpm 12.25: Rust Crate Integration & Enhanced Package Management'
description: 'pnpm 12.25 introduces direct support for building and running Rust crates globally. It also expands `pnpm pack` to accept various package specs and adds dotted key support for configuration.'
photo: 'https://opengraph.githubassets.com/511666e8ae4edc82931e070b4bfb033cecaa139cca5ed314a06dba973334c0ba/pnpm/pnpm/releases/tag/v12.25.0'
original_url: https://github.com/pnpm/pnpm/releases/tag/v12.25.0
source_name: 'pnpm Releases'
source_author: ''
tags: [nodejs, tooling, release, dx]
significance: 2
---

## Summary & Key Takeaways

- pnpm now allows global installation and execution of Rust crates using `pnpm add -g crate:<name>` and `pnx crate:<name>`.
- A dedicated `rustup` instance is installed by pnpm for managing Rust toolchains, keeping `~/.rustup` clean.
- The `pnpm pack` command now supports various package specifications, including registry packages, Git repos, and tarball URLs.
- Security fixes are included, such as refusing dependencies with invalid `package.json` names.
- `pnpm config set` now accepts dotted keys for granular YAML configuration updates.
- `pnpm patch-commit` can now record changes to binary files.

## Our Commentary

This is a fascinating direction for pnpm. Integrating Rust crates directly into a JavaScript package manager? I'm not sure how I feel about the scope creep, but it's undeniably powerful. We've seen Bun try to be an all-in-one runtime; pnpm seems to be pushing for an all-in-one package manager. The `pnpm pack` improvements are solid, though. That's just good DX. But the Rust stuff... it's a lot to take in.
