---
layout: article
title: "Hosting SQLite Databases on Bluesky's AT Protocol"
description: "Alex Garcia's dbshare.town lets users share SQLite files directly on Personal Data Servers via AT Protocol with CORS support."
photo: 'https://static.simonwillison.net/static/2026/dbshare-squirrels.webp'
original_url: https://simonwillison.net/2026/Dec/9/dbshare-town/
source_name: "Simon Willison's Weblog"
source_author: 'Simon Willison'
tags: [web-platform, browser, open-source]
significance: 2
---

## Summary & Key Takeaways

- `dbshare.town` allows publishing public and private SQLite databases via Bluesky's AT Protocol.
- Utilizes Personal Data Server (PDS) file hosting capabilities beyond standard social posts.
- Leverages open CORS headers on PDS blobs to enable direct client-side querying via Datasette Lite.
- Relies on stable content-hash URLs for persistent database referencing.

## Our Commentary

I love weird uses of decentralized infrastructure. Storing flat SQLite files inside a social network's PDS layer just because the specs allow it? That's classic indie web hacking.
