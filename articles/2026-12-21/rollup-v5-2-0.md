---
layout: article
title: 'Rollup v5.2.0 Released'
description: 'Rollup v5.2.0 is out with default sanitizeFileName detection flags and non-ASCII IIFE bundle support.'
photo: 'https://opengraph.githubassets.com/53f55b58c0834edfb77e91046fe249df6bb95c2656d87a5ca01cd0f63c5b06b5/rollup/rollup/releases/tag/v5.2.0'
original_url: https://github.com/rollup/rollup/releases/tag/v5.2.0
source_name: 'Rollup Releases'
source_author: ''
tags: [release, tooling, build-tools]
significance: 1
---

## Summary & Key Takeaways

- Adds a flag to detect if the default `sanitizeFileName` implementation is used.
- Resolves AST-related bugs when non-final transformers return an AST.
- Ignores inherited properties in `output.paths` and `output.globals`.
- Extends valid identifier checks to support non-ASCII letters in IIFE bundle names.
- Clarifies watch mode behavior regarding the cache option.

## Our Commentary

Just a solid, quiet update to Rollup. Nothing earth-shattering here, but nice to see non-ASCII IIFE bundle names finally behaving properly.
