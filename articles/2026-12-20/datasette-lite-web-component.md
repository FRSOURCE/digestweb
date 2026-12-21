---
layout: article
title: 'Embed Datasette Anywhere with the New datasette-lite Web Component'
description: 'Simon Willison released a new npm package that turns Datasette Lite into a reusable Web Component powered by Pyodide and WebAssembly.'
photo: 'https://img.youtube.com/vi/-UymVrp2UnA/maxresdefault.jpg'
original_url: https://simonwillison.net/2026/Dec/20/datasette-lite-web-component/
source_name: "Simon Willison's Weblog"
source_author: 'Simon Willison'
tags: [browser, web-platform, wasm, open-source]
significance: 2
---

## Summary & Key Takeaways

- Turns Datasette Lite into a reusable Web Component via an npm package or CDN.
- Runs entirely inside the browser using Pyodide and WebAssembly.
- Includes a configuration UI tool to generate drop-in HTML snippets.
- Simplifies self-hosting SQLite databases without complex setup.

## Our Commentary

I love seeing Python-heavy tools like Datasette find clean bridges into the browser through WebAssembly. Packing an entire SQL database and UI into a single custom element feels like pure magic. There is something delightfully rebellious about running server-grade data tools completely client-side.
