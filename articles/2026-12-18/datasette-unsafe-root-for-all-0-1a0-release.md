---
layout: article
title: 'datasette-unsafe-root-for-all 0.1a0 Released'
description: 'A tiny Datasette plugin that grants root session access to all incoming requests for local testing convenience.'
photo: 'https://picsum.photos/id/185/800/450'
original_url: https://simonwillison.net/2026/Dec/18/datasette-unsafe-root-for-all/
source_name: "Simon Willison's Weblog"
source_author: 'Simon Willison'
tags: [open-source, tooling]
significance: 1
---

## Summary & Key Takeaways

- Implements an actor hook that returns a root user for every request.
- Designed strictly for local development and testing new plugins without auth friction.

## Our Commentary

A classic developer convenience hack. Never let this anywhere near production, but for locally spinning up and testing plugins without clicking login buttons, it saves precious seconds.
