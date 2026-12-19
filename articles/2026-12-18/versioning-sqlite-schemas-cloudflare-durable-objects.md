---
layout: article
title: 'Versioning SQLite Schemas in Cloudflare Durable Objects'
description: 'Learn how to safely track schema versions and apply missing database migrations for hibernating Cloudflare Durable Objects.'
photo: 'https://blog.master.dev/wp-json/social-image-generator/v1/image/12493'
original_url: https://blog.master.dev/versioning-sqlite-schemas-in-cloudflare-durable-objects/
source_name: 'Frontend Masters Blog'
source_author: ''
tags: [backend, tutorial, performance]
significance: 2
---

## Summary & Key Takeaways

- Addresses the challenge of waking up hibernating Durable Objects that are behind on schema versions.
- Uses strongly consistent key-value storage to track active database versions.
- Executes missing migrations inside transactionally safe blocks upon wake-up.

## Our Commentary

Stateful serverless computing brings fascinating edge cases, especially when edge instances wake up from hibernation in an archaic state. Managing transactional migrations on the fly without locking up requests is a fun puzzle to solve.
