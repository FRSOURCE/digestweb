---
layout: article
title: 'Vitest v5.2.0-beta.1 Introduces New Testing Features'
description: "Vitest's latest beta brings new features like AsyncLocalStorage for task tracking, improved fake timers with `tickMode`, and experimental options for seeding random values in tests."
photo: 'https://opengraph.githubassets.com/0010c5b27700c71f9968969b7b75c0bc93ac962cca3d87601cdceb6dcd990441/vitest-dev/vitest/releases/tag/v5.2.0-beta.1'
original_url: https://github.com/vitest-dev/vitest/releases/tag/v5.2.0-beta.1
source_name: 'Vitest Releases'
source_author: ''
tags: [testing, javascript, tooling, release]
significance: 2
---

## Summary & Key Takeaways

- Vitest v5.2.0-beta.1 is now available with new features.
- It introduces `AsyncLocalStorage` for tracking current tasks in tests.
- Fake timers now support a `tickMode` option for more control.
- Experimental features include adding a `seed` option and `context.random`.
- Users can now use `vi.useFakeRandom` and `restoreRandom`.
- The update also allows seeding test repeats with `--replay-seed`.
- Seeds are now displayed in test reports and the UI.
- Performance improvements include parsing inlined modules once.

## Our Commentary

A beta release with some genuinely useful testing features. The `AsyncLocalStorage` for task tracking is a nice touch, and the random seeding options feel like a big win for reproducible tests. I'm also intrigued by the mention of Claude Opus 5.5 contributing to a feature – it's a small detail, but it makes me wonder how much AI is now directly involved in writing core library code.
