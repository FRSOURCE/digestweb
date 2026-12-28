---
layout: article
title: 'Publishing Git Repos with Static Site Generators'
description: "Explore how to migrate public projects away from GitHub to static hosting using Git's dumb protocol."
photo: 'https://picsum.photos/id/464/800/450'
original_url: https://simonwillison.net/2026/Dec/27/git-repos-static/
source_name: "Simon Willison's Weblog"
source_author: 'Simon Willison'
tags: [open-source, tooling]
significance: 2
---

## Summary & Key Takeaways

- Alex Chan migrated public projects from GitHub to self-hosted static file servers.
- The approach leverages Git's 'dumb protocol' to serve read-only repositories over standard HTTP.
- It offers an independent alternative for hosting code without relying on proprietary forges.
- Setup requires minimal configuration on a standard static file server.

## Our Commentary

There's something deeply satisfying about taking infrastructure back into your own hands. Relying entirely on giant code hosts feels a bit brittle lately, so seeing people lean back into raw static file servers for Git repos is a breath of fresh air.
