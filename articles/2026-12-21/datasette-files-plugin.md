---
layout: article
title: 'Datasette Files Adds Integrated Storage to Datasette'
description: 'The new datasette-files plugin brings robust file management, database BLOB storage, and S3 support to Datasette.'
photo: 'https://img.youtube.com/vi/m_CXDoCtn1Q/maxresdefault.jpg'
original_url: https://simonwillison.net/2026/Dec/21/datasette-files/
source_name: "Simon Willison's Weblog"
source_author: 'Simon Willison'
tags: [python, open-source, tooling]
significance: 2
---

## Summary & Key Takeaways

- Adds file storage and management capabilities to Datasette instances.
- Supports storing file contents in database BLOB tables, local filesystems, or object storage via S3 plugins.
- Allows attaching files to existing rows or auto-populating tables from uploaded batches.
- Fully previewable directly in the browser using Datasette Lite.

## Our Commentary

Datasette continues to be a gold standard for lightweight data tooling. Adding pluggable file management makes local data wrangling that much sweeter.
