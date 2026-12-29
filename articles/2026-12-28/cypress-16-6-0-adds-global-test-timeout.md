---
layout: article
title: 'Cypress 16.6.0 Adds Global testTimeout Configuration'
description: 'Cypress introduces the testTimeout option to automatically fail tests that exceed a specified time limit.'
photo: 'https://www.cypress.io/og/blog/post/put-a-time-limit-on-every-cypress-test-with-testtimeout.png?v=fdfd9275'
original_url: https://www.cypress.io/blog/put-a-time-limit-on-every-cypress-test-with-testtimeout/
source_name: 'Cypress Blog'
source_author: ''
tags: [testing, tooling, release]
significance: 2
---

## Summary & Key Takeaways

- Cypress 16.6.0 introduces the `testTimeout` configuration option.
- Automatically fails tests and their hooks when they exceed a chosen time limit.
- Helps catch hanging tests and prevents CI pipelines from stalling indefinitely.
- Hooks share the clock context during timeout calculations.
- Simplifies debugging flaky or excessively slow end-to-end tests.

## Our Commentary

We have all stared blankly at a CI run frozen for twenty minutes because a single Cypress test decided to hang. Having a native timeout option saves us from writing clumsy workarounds. It's a small change, but it makes dealing with flaky end-to-end tests just a tiny bit less painful.
