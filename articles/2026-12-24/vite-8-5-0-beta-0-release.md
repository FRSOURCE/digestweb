---
layout: article
title: 'Vite 8.5.0-beta.0 Adds Experimental Import Attributes'
description: 'The latest Vite beta brings experimental import attributes, Sass v2 support, and several build optimizations.'
photo: 'https://opengraph.githubassets.com/559746a146e2ccffdd37cd44b12dfed33bef87096f44e30f1077c619e831ff71/vitejs/vite/releases/tag/v8.5.0-beta.0'
original_url: https://github.com/vitejs/vite/releases/tag/v8.5.0-beta.0
source_name: 'Vite Blog'
source_author: ''
tags: [tooling, build-tools, release]
significance: 2
---

## Summary & Key Takeaways

- Adds experimental import attributes support across builds, dev servers, and globs.
- Introduces renderBundle hook support and implements renderBuiltUrl.
- Adds support for Sass v2 dependencies.
- Deprecates `.wasm?init` in favor of source phase imports.
- Includes performance improvements for preloading lists and SSR pre-transformations.

## Our Commentary

We love watching Vite slowly chew through the bleeding edge of browser specs. Import attributes are finally clicking into place everywhere. Honestly, trying to keep track of how all these experimental flags interact with bundlers makes my head spin sometimes, but it's exciting to see it land.
