---
layout: article
title: 'How datasette.io is built on top of Datasette'
description: 'A peek into the architecture powering datasette.io, the advent calendar, and video transcript generation.'
photo: 'https://img.youtube.com/vi/g3VUzwIihqU/maxresdefault.jpg'
original_url: https://simonwillison.net/2026/Dec/19/datasette-io/
source_name: "Simon Willison's Weblog"
source_author: 'Simon Willison'
tags: [python, open-source, tooling, ai]
significance: 2
---

## Summary & Key Takeaways

- Explores the infrastructure behind datasette.io and its recent advent calendar.
- Details the baked data architectural pattern used for static site generation.
- Shows how video transcripts are generated using MacWhisper.
- Highlights the use of Claude Code to assist in building features.

## Our Commentary

I love a good dogfooding story, and watching Simon build his own ecosystem out in public never gets old. There's something deeply satisfying about baking data straight into static SQLite files instead of spinning up heavy database servers for simple content sites.
