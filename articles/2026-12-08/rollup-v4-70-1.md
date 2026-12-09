---
layout: article
title: 'Rollup v4.70.1 Released'
description: 'Rollup v4.70.1 fixes an issue preserving inferred names of anonymous functions and classes in SystemJS exports.'
photo: 'https://opengraph.githubassets.com/2a50feb68cd43c165de0a0f7f79f698aaa0c27eb0155895acf7875f5906fa726/rollup/rollup/releases/tag/v4.70.1'
original_url: https://github.com/rollup/rollup/releases/tag/v4.70.1
source_name: 'Rollup Releases'
source_author: ''
tags: [tooling, release]
significance: 1
---

## Summary & Key Takeaways

- Ensures exported anonymous functions keep their inferred names from declarations.
- Fixes SystemJS export binding behavior.
- Updates documentation for CLI and JS API statements.

## Our Commentary

A tiny fix for a very specific module format edge case. If you aren't wrestling with SystemJS bindings today, you can safely skip this update.
