---
layout: article
title: 'Nuxt 5.0.0 Alpha 2 Drops'
description: 'The second alpha of Nuxt 5 lands with string cookies by default, breaking changes, and internal cleanups.'
photo: 'https://opengraph.githubassets.com/cdc962bb82a1714acbacb9ec041205ede56bd835f5b45a75e07c46bb7d609ee6/nuxt/nuxt/releases/tag/v5.0.0-alpha.1'
original_url: https://github.com/nuxt/nuxt/releases/tag/v5.0.0-alpha.1
source_name: 'Nuxt Releases'
source_author: ''
tags: [frameworks, vue, release]
significance: 3
---

## Summary & Key Takeaways

- Nuxt 5 pushes forward with its second alpha release for early adopters.
- `useCookie` now reads and writes plain strings by default instead of attempting automatic JSON parsing.
- Added a new `$cookie` utility for direct cookie reads and writes without creating a ref.
- Requires Nitro v3 or explicit configuration to stay on Nitro v2.
- Includes several breaking changes since alpha.0 to clean up legacy code.
- The upgrade guide provides drop-in composables to handle previous JSON-stringified values.
- Early testing is encouraged, though bugs and further breaking changes are expected.

## Our Commentary

Breaking cookie parsing feels overdue in theory, but I can already picture the panic upgrading apps where random strings suddenly have literal quotes wrapped around them. It's messy, but cleaning up the API surface now will save headaches later.
