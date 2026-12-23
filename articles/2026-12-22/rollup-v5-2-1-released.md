---
layout: article
title: 'Rollup v5.2.1 Released'
description: 'The latest Rollup release fixes several bugs related to tree-shaking, destructuring property access, and chunk ordering.'
photo: 'https://opengraph.githubassets.com/62e6a0fb86075b3b18249dbed8cd3836d9ab485c73070fd54ef12778807bc73b/rollup/rollup/releases/tag/v5.2.1'
original_url: https://github.com/rollup/rollup/releases/tag/v5.2.1
source_name: 'Rollup Releases'
source_author: ''
tags: [tooling, build-tools, release]
significance: 2
---

## Summary & Key Takeaways

- Fixes issues with line breaks in block comments altering tree-shaken expressions
- Ensures entry chunks are returned in a deterministic input order
- Resolves variable shadowing problems with SystemJS exports
- Fully includes object properties accessed via destructuring
- Keeps the correct semantics for simplified delete and typeof operands

## Our Commentary

Rollup putting out solid maintenance releases always feels like watching someone meticulously oil a complex clockwork engine. Nothing flashy here, just raw engine tuning that keeps our production builds from silently exploding. I'm always amazed by the weird edge cases people manage to hit with tree-shaking.
