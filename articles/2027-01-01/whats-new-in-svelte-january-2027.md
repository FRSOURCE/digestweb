---
layout: article
title: 'What’s new in Svelte: January 2027'
description: 'Svelte kicks off 2027 with TypeScript 7 support, new deep reactivity APIs, and the deprecation of several legacy syntax patterns.'
photo: 'https://picsum.photos/id/980/800/450'
original_url: https://svelte.dev/blog/whats-new-in-svelte-january-2027
source_name: 'Svelte Blog'
source_author: ''
tags: [frameworks, svelte, typescript, release]
significance: 3
---

## Summary & Key Takeaways

- TypeScript 7 support is now fully integrated across SvelteKit, svelte-check, the VS Code extension, and package tools.
- Svelte 5.62 introduces new automated CLI migration commands for updating projects.
- The new `$state.deep` and `$derived.deep` APIs allow explicit opt-in to deeply reactive state.
- `$state.eager` now reads the latest value during effect teardown functions.
- A new `onAnimationFrame` lifecycle helper runs callbacks on each frame until effects re-run.
- Legacy mode, actions (`use:`), and `class:` directives are officially deprecated in favor of new primitives.
- New accessibility warnings now flag unmuted autoplaying media elements.

## Our Commentary

Watching Svelte aggressively prune its own garden is thrilling. They are ripping out legacy mode and old syntax without looking back, forcing everyone onto runes and attachments. I love a framework that has the nerve to just say 'we are doing it better now, move on.'
