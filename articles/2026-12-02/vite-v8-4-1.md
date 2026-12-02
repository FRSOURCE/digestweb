---
layout: article
title: 'Vite v8.4.1 Released'
description: 'Vite v8.4.1 arrives with Rolldown CSS module size integration and internal bug fixes.'
photo: 'https://opengraph.githubassets.com/c7d37444b0ec15d2c1e1f372d560eeb6b808e6a0f8688169760f95b5cb7e1b61/vitejs/vite/releases/tag/v8.4.1'
original_url: https://github.com/vitejs/vite/releases/tag/v8.4.1
source_name: 'Vite Blog'
source_author: ''
tags: [tooling, build-tools, release]
significance: 1
---

## Summary & Key Takeaways

- Updates Rolldown-related dependencies and exposes ResolvedEnvironmentOptions.
- Fixes a fallback issue for es-module-lexer when WASM SIMD is unavailable.
- Treats Bun as a runtime builtin instead of a Node builtin.
- Avoids descriptor round-trips when injecting the SSR flag during builds.

## Our Commentary

Another day, another solid drop from the Vite crew. Watching them slowly stitch Rolldown deeper into the core machinery makes you realize how relentless the build-tool arms race has become.
