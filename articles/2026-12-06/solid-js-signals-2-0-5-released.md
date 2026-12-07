---
layout: article
title: 'SolidJS Signals v2.0.5 Released'
description: 'Minor patch update for SolidJS signals improving root allocation performance and fixing edge cases in cleanup scopes.'
photo: 'https://opengraph.githubassets.com/16975f47614104b7230387dfa72621aebf57685a36ad0f24ef5caca819d01bdf/solidjs/solid/releases/tag/%40solidjs/signals%402.0.5'
original_url: https://github.com/solidjs/solid/releases/tag/%40solidjs%2Fsignals%402.0.5
source_name: 'SolidJS Releases'
source_author: ''
tags: [framework, release]
significance: 1
---

## Summary & Key Takeaways

- Optimizes `createRoot` initialization to be 10-25% faster in Node microbenchmarks.
- Fixes pending state bugs with declared reloads.
- Cleans up cleanup ownership scopes during teardown.

## Our Commentary

Getting internal reactive primitives faster without changing public behavior is always neat plumbing work.
