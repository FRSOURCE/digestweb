---
layout: article
title: 'Bun 1.5 Ships with Native AOT Compilation and Built-in Tooling'
description: 'Bun 1.5 arrives with ahead-of-time compilation to machine code, a built-in type checker, linter, formatter, and native Vitest test running.'
photo: 'https://bun.com/og/blog/bun-v1.5.png'
original_url: https://bun.com/blog/bun-v1.5
source_name: 'Bun Blog'
source_author: 'Jarred Sumner'
tags: [bun, tooling, release, performance]
significance: 4
---

## Summary & Key Takeaways

- Bun 1.5 introduces ahead-of-time (AOT) compilation of TypeScript and JavaScript straight to machine code.
- Includes an integrated type checker to speed up development workflows without external overhead.
- Ships with a built-in linter and formatter to standardize code style natively.
- Adds native support for running Vitest test suites out of the box.

## Our Commentary

Bun continues its relentless march of bundling everything under the sun into a single binary. AOT compilation to machine code feels like a massive leap for a runtime that started out just trying to be a fast package manager and bundler. I love seeing the ecosystem move toward reducing the toolchain bloat, though part of me wonders how hard debugging compiled output will get when things inevitably break at 2am.
