---
layout: article
title: 'Datasette Edit Runs Entirely in Your Browser'
description: 'Datasette Edit brings private SQLite database manipulation and optional AI exploration entirely to the browser via WebAssembly.'
photo: 'https://img.youtube.com/vi/gC27QLuCSAA/maxresdefault.jpg'
original_url: https://simonwillison.net/2026/Dec/23/datasette-edit/
source_name: "Simon Willison's Weblog"
source_author: 'Simon Willison'
tags: [browser, wasm, ai, open-source]
significance: 3
---

## Summary & Key Takeaways

- Datasette Edit provides in-browser manipulation of SQLite database files.
- Built on top of Datasette Lite using WebAssembly and Pyodide.
- Operates entirely client-side for private file editing.
- Integrates optional AI-powered data cleaning through a Datasette Agent backend.
- Connects directly with user OpenRouter accounts for LLM interactions.

## Our Commentary

Running a full database editor with Python and WASM inside a tab is already cool, but wiring it up to local agents via OpenRouter without spinning up a server backend is peak modern tooling.
