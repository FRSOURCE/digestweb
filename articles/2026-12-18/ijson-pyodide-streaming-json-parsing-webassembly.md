---
layout: article
title: 'ijson-pyodide Brings Streaming JSON Parsing to WebAssembly'
description: 'A new Pyodide wheel for the ijson Python library enables streaming JSON parsing inside WebAssembly and Datasette Lite.'
photo: 'https://picsum.photos/id/171/800/450'
original_url: https://simonwillison.net/2026/Dec/18/ijson-pyodide/
source_name: "Simon Willison's Weblog"
source_author: 'Simon Willison'
tags: [wasm, open-source, browser]
significance: 2
---

## Summary & Key Takeaways

- Publishes a Pyodide-compatible wheel for the ijson streaming parser.
- Bridges compatibility gaps for running Python data tools inside WebAssembly environments.
- Useful for dependency management configurations targeting browser-based Python runtimes like Datasette Lite.

## Our Commentary

The sheer amount of glue code required to make traditional Python packages run happily inside WebAssembly browsers is staggering. Hats off to folks building these wheels so client-side Python data apps can actually function without throwing obscure import errors.
