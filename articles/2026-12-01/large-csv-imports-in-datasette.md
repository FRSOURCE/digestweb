---
layout: article
title: 'Streaming Large CSV Imports Directly in Datasette'
description: 'Simon Willison demonstrates how Datasette 1.0a46 streams and parses large CSV files entirely in the browser before sending batches to the insert API.'
photo: 'https://picsum.photos/id/624/800/450'
original_url: https://simonwillison.net/2026/Dec/1/large-csv-imports-in-datasette-datasette-advent-day-1/
source_name: "Simon Willison's Weblog"
source_author: 'Simon Willison'
tags: [python, open-source, tutorial]
significance: 2
---

## Summary & Key Takeaways

- Kicks off a December advent calendar highlighting new Datasette features.
- Demonstrates browser-based streaming and parsing of large CSV and TSV files.
- Uploads 26,000 rows of iNaturalist data in seconds using the insert API.
- Showcases built-in faceting and a new column reordering UI.

## Our Commentary

Client-side file streaming is such a clean architectural pattern. Pushing the heavy lifting of parsing gigabytes of CSV into the browser keeps the server lean and snappy.
