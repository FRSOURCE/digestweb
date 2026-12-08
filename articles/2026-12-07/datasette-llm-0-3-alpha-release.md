---
layout: article
title: 'datasette-llm 0.3a0 Adds Model Management UI'
description: 'A new alpha release for datasette-llm introduces dynamic model routing and permission management directly inside the dashboard.'
photo: 'https://static.simonwillison.net/static/2026/datasette-llm-ui.webp'
original_url: https://simonwillison.net/2026/Dec/7/datasette-llm-2/
source_name: "Simon Willison's Weblog"
source_author: 'Simon Willison'
tags: [ai, open-source]
significance: 1
---

## Summary & Key Takeaways

- Introduces a management interface at `/-/llm` for controlling model availability.
- Tracks change history and permission scopes for multi-user setups.

## Our Commentary

Adding centralized permission controls to local multi-tenant data tooling makes self-hosted AI stacks infinitely more practical for small teams.
