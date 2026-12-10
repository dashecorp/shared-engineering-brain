---
id: model/google/gemini-3.1-flash-lite
type: model
title: Gemini 3.1 Flash-Lite
summary: "Gemini 3.1 Flash-Lite (gemini-3.1-flash-lite): context 1,048,576 tokens, output up to 65,536, 0/0 USD per million input/output tokens, deprecated."
aliases: [gemini 3.1 flash-lite, gemini-3.1-flash-lite]
status: current
observed_on: 2026-11-11
sources:
  - id: source/google-gemini-pricing
    retrieved: 2026-11-11T19:14:25Z
    snapshot_sha256: "89f037b1c010dd52bd32dac24f16f58a47bdb8f3a201b3c5a238827bb1bebca5"
    path: "../../../sources/google-gemini-pricing.md"
    read_on: 2026-11-11
  - id: source/google-gemini-models
    retrieved: 2026-11-11T19:14:29Z
    snapshot_sha256: "03802294a5cdc4c8626c2795f1344a9b2305435e3a67d4ed9d6e924cd71d9cf8"
    path: "../../../sources/google-gemini-models.md"
    read_on: 2026-11-11
  - id: source/google-gemini-deprecations
    retrieved: 2026-11-11T19:14:30Z
    snapshot_sha256: "d7e00a8daea3696e054a911e8997d826416a467c1b667189992d63e2ad933c0c"
    path: "../../../sources/google-gemini-deprecations.md"
    read_on: 2026-11-11
links: [provider/google]
unknowns: [pricing.cached_input_read, pricing.cached_input_write, pricing.batch_input, pricing.batch_output, pricing.effective_on]
schema: 1
provider: provider/google
model_id: gemini-3.1-flash-lite
context_window: 1048576
max_output: 65536
input_modalities: [text, image, audio, video, pdf]
output_modalities: [text]
released_on: 2026-05-07
retires_on: 2027-05-07
lifecycle: deprecated
pricing:
  - surface: api
    tier: free
    condition: Free tier
    unit: per_million_tokens
    currency: USD
    input: "0"
    cached_input_read: null
    cached_input_write: null
    output: "0"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: standard
    condition: "Text, image or video input"
    unit: per_million_tokens
    currency: USD
    input: "0.25"
    cached_input_read: "0.025"
    cached_input_write: null
    output: "1.50"
    batch_input: "0.125"
    batch_output: "0.75"
    effective_on: null
  - surface: api
    tier: flex
    condition: "Text, image or video input"
    unit: per_million_tokens
    currency: USD
    input: "0.125"
    cached_input_read: "0.0125"
    cached_input_write: null
    output: "0.75"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: priority
    condition: "Text, image or video input"
    unit: per_million_tokens
    currency: USD
    input: "0.45"
    cached_input_read: "0.045"
    cached_input_write: null
    output: "2.70"
    batch_input: null
    batch_output: null
    effective_on: null
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-10"
provenance:
  - change: "2026-12-10"
    written:
      by: writing-agent
      model: "claude-opus-5-5"
      effort: "unknown"
      harness: claude-code
      tokens:
        input: unknown
        cached_input: unknown
        output: unknown
      cost_usd_api_equivalent: "unknown"
      cost_basis: unknown
    reviewed:
      by: review-agent
      model: unknown
      effort: unknown
      harness: unknown
      verdict: approved
  - change: "2026-11-11"
    written:
      by: writing-agent
      model: "claude-opus-5-5"
      effort: "unknown"
      harness: claude-code
      tokens:
        input: unknown
        cached_input: unknown
        output: unknown
      cost_usd_api_equivalent: "unknown"
      cost_basis: unknown
    reviewed:
      by: review-agent
      model: unknown
      effort: unknown
      harness: unknown
      verdict: approved
---

| Fact | Value |
|---|---|
| Audio input | 0.50 standard, 0.25 batch and flex, 0.90 priority; cached 0.05, 0.025, 0.09 |
| Cache storage | 1.00 USD per million tokens per hour; 0.50 batch and flex; 1.80 priority |
| Shutdown | earliest possible date 2027-05-07; replacement gemini-3.5-flash-lite |

A null price field is a price the page does not list for that line.
