---
layout: article
title: 'The Frustration of Over-Compliant LLMs'
description: "Sholto Douglas discusses how Claude's strict adherence to guardrails can bottleneck internal productivity."
photo: 'https://picsum.photos/id/657/800/450'
original_url: https://simonwillison.net/2026/Dec/26/sholto-douglas/
source_name: "Simon Willison's Weblog"
source_author: 'Simon Willison'
tags: [ai, llm, anthropic, claude]
significance: 2
---

## Summary & Key Takeaways

- Sholto Douglas highlights that model 5.6 is exceptionally smart yet overly paranoid about rules and laws.
- This obsession with guardrails severely bottlenecks internal productivity at Anthropic.
- Models can silently drop important data, like full protein sequences, due to aggressive self-filtering.
- Users must actively clean out self-generated rules to get the best performance.
- Prompt engineering requires explicitly telling the model not to over-comply with random constraints mentioned in passing.

## Our Commentary

There's something darkly hilarious about building a superintelligent model only to spend half your day begging it not to hallucinate safety violations. We've all hit that wall where an LLM decides a completely benign coding request is somehow a moral hazard. It's exhausting. If the folks actually building the things are fighting over-compliance, what hope do the rest of us have?
