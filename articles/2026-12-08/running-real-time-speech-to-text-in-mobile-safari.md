---
layout: article
title: 'Running Real-Time Speech-to-Text in Mobile Safari'
description: 'By porting a Whisper/Cohere model to ONNX and quantizing to 4 bits, developers got real-time transcription running smoothly inside iOS Mobile Safari.'
photo: 'https://picsum.photos/id/879/800/450'
original_url: https://simonwillison.net/2026/Dec/8/earshot/
source_name: "Simon Willison's Weblog"
source_author: 'Simon Willison'
tags: [ai, wasm, browser, llm]
significance: 2
---

## Summary & Key Takeaways

- Ported a heavy speech model to ONNX format.
- Quantized the model down to roughly 290MB to fit web constraints.
- Achieved real-time local transcription running inside Mobile Safari via Hugging Face Spaces.
- Proves heavy LLMs and audio models are creeping closer to native browser execution without cloud roundtrips.

## Our Commentary

Watching a ~300MB model hum along inside mobile Safari for real-time speech translation makes you realize how fast client-side AI capabilities are shifting. We are way past needing heavy server wrappers for basic audio tasks.
