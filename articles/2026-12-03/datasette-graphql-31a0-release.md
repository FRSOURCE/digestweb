---
layout: article
title: 'datasette-graphql 3.1a0 Released'
description: 'The Datasette GraphQL plugin now supports authenticated queries and bundles GraphiQL 4.'
photo: 'https://picsum.photos/id/620/800/450'
original_url: https://simonwillison.net/2026/Dec/3/datasette-graphql/
source_name: "Simon Willison's Weblog"
source_author: 'Simon Willison'
tags: [open-source, release, tooling]
significance: 1
---

## Summary & Key Takeaways

- GraphQL queries now run under the signed-in actor context.
- Supports both cookie and API token authentication.
- Upgrades bundled GraphiQL to version 4.1.2.
- Enables live demos running directly inside Datasette Lite.
- Requires Datasette 1.0a47 or newer.

## Our Commentary

Auth support for the GraphQL endpoint makes this plugin infinitely more useful for real apps. Bumping GraphiQL just short of version 5 to avoid Monaco on mobile devices is a very pragmatic UI call.
