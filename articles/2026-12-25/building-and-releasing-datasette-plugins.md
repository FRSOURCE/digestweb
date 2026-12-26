---
layout: article
title: 'Building and Releasing Datasette Plugins with Cookiecutter'
description: 'Simon Willison details his end-to-end process for building, testing, and publishing a new Datasette plugin using GitHub Actions and Claude Code.'
photo: 'https://img.youtube.com/vi/28nDezBQD38/maxresdefault.jpg'
original_url: https://simonwillison.net/2026/Dec/25/building-datasette-plugins/
source_name: "Simon Willison's Weblog"
source_author: 'Simon Willison'
tags: [python, open-source, tooling]
significance: 2
---

## Summary & Key Takeaways

- Uses the datasette-plugin cookiecutter template to bootstrap development.
- Relies on GitHub Actions for automated testing and publishing to PyPI.
- Demonstrates building datasette-sparklines to render inline charts from JSON arrays.
- Leverages Claude Code as an interactive assistant during the build process.

## Our Commentary

Watching someone who actually knows what they're doing ship a plugin start-to-finish is strangely soothing. Too many toolchain articles leave out the messy middle, but this is pure, practical workflow.
