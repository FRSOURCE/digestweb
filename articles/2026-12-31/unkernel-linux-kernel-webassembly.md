---
layout: article
title: 'Unkernel Runs a Real Linux Kernel in WebAssembly'
description: 'Discover unkernel, a project that compiles a genuine Linux kernel to WebAssembly for fast, lightweight micro-VM sandboxing.'
photo: 'https://picsum.photos/id/431/800/450'
original_url: https://simonwillison.net/2026/Dec/31/unkernel/
source_name: "Simon Willison's Weblog"
source_author: 'Simon Willison'
tags: [wasm, browser, rust, python]
significance: 3
---

## Summary & Key Takeaways

- unkernel compiles a real Linux kernel directly into WebAssembly.
- Handles system calls natively within the WASM runtime rather than emulating an entire machine.
- Maintained by Pooya Parsa of the UnJS ecosystem.
- Can be used via unkernel-rs as a micro-VM in Python and Rust.
- Enables cheap Linux environments inside serverless functions like Cloudflare Durable Objects.

## Our Commentary

I love weird systems engineering experiments like this. Running a full Linux kernel inside WASM without reaching for heavy hardware emulation feels like wizardry. There is massive potential here for lightweight serverless sandboxes that don't make you want to cry when configuring them.
