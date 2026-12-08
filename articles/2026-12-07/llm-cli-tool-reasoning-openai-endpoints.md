---
layout: article
title: 'LLM CLI Tool Gains Native Reasoning and OpenAI Endpoints'
description: 'Simon Willison showcases reasoning token support and versatile OpenAI-compatible endpoint integration in the LLM CLI utility.'
photo: 'https://img.youtube.com/vi/Sseapp4W3yk/maxresdefault.jpg'
original_url: https://simonwillison.net/2026/Dec/7/llm/
source_name: "Simon Willison's Weblog"
source_author: 'Simon Willison'
tags: [ai, tooling, open-source]
significance: 2
---

## Summary & Key Takeaways

- Supports streaming reasoning tokens as grey text in standard error.
- Provides a single-command interface for any OpenAI-compatible API endpoint.
- Leverages `uvx` for zero-install execution workflows.
- Integrates tightly with Datasette and related ecosystem plugins.

## Our Commentary

The sheer utility of Simon's CLI tool chain for hacking on local models with `uvx` is unmatched. Being able to pipe local weights straight into a quick prompt without messing with virtual environments is absolute bliss.
