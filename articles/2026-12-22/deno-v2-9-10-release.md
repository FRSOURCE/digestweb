---
layout: article
title: 'Deno v2.9.10 Release'
description: 'Deno 2.9.10 ships with JSR CLI integration for publishing, along with multiple stability fixes.'
photo: 'https://opengraph.githubassets.com/e35aee815748c3c5b0cce9ce1a2a3d37c3bc6c4e896396ad7e982710b86e3776/denoland/deno/releases/tag/v2.9.10'
original_url: https://github.com/denoland/deno/releases/tag/v2.9.10
source_name: 'Deno Releases'
source_author: ''
tags: [deno, release]
significance: 2
---

## Summary & Key Takeaways

- Integrates the JSR CLI directly into deno publish and deno pack
- Fixes native HTTP response handle garbage collection ownership
- Resolves module provenance tracking issues in the module map
- Addresses stability concerns in node:vm and HTTP parser modules

## Our Commentary

Deno just keeps hammering away at Node compatibility and ecosystem integration. Tighter JSR integration makes publishing feel much smoother. It's wild how far this runtime has come in terms of dropping into existing workflows.
