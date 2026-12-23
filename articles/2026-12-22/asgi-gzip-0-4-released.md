---
layout: article
title: 'asgi-gzip 0.4 Released'
description: "The asgi-gzip library catches up with Starlette's latest compression features, adding threaded handling."
photo: 'https://picsum.photos/id/949/800/450'
original_url: https://simonwillison.net/2026/Dec/22/asgi-gzip/
source_name: "Simon Willison's Weblog"
source_author: 'Simon Willison'
tags: [python, performance]
significance: 2
---

## Summary & Key Takeaways

- Imitates Starlette's updated gzip compression routines
- Offloads compression tasks for large responses to background threads
- Excludes threading optimizations when running under Pyodide

## Our Commentary

Scraping another library's implementation details to keep your own utility in sync is a hilarious hack. Moving large compression workloads to background threads makes total sense for keeping event loops unblocked.
