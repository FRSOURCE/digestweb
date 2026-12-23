---
layout: article
title: 'Using OpenTelemetry Traces in Datasette to Fix Slow SQL'
description: 'A practical look at tracking down performance bottlenecks in large datasets using OpenTelemetry and Datasette plugins.'
photo: 'https://img.youtube.com/vi/37mhB09h6E4/maxresdefault.jpg'
original_url: https://simonwillison.net/2026/Dec/22/opentelemetry-traces/
source_name: "Simon Willison's Weblog"
source_author: 'Simon Willison'
tags: [performance, tooling, tutorial]
significance: 2
---

## Summary & Key Takeaways

- Alex Garcia added OpenTelemetry support to Datasette earlier this year.
- A new video demonstrates tracking down a slow SQL query on a database of 7 million flights.
- The debugging process uses the local `datasette-otel-viewer` plugin.
- Traces can also be exported to JSON or Parquet via OTLP endpoints or file exporters.
- Simple indexing ultimately resolves the performance bottleneck identified in the trace.

## Our Commentary

There is something deeply satisfying about watching a trace instantly point right at a missing index. We love seeing OpenTelemetry creeping into smaller, local-first developer tools rather than just massive enterprise APM stacks.
