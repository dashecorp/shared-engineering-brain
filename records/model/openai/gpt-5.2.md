---
id: model/openai/gpt-5.2
type: model
title: GPT-5.2
summary: "GPT-5.2 (gpt-5.2): context 400,000 tokens, output up to 128,000, 1.75/14.00 USD per million input/output tokens, active."
aliases: [gpt-5.2, gpt-5.2-2025-12-11]
status: current
observed_on: 2026-11-11
sources:
  - id: source/openai-pricing
    retrieved: 2026-11-11T19:14:17Z
    snapshot_sha256: "084b6e8db82d03cd75bbecba019eb7f5f539c8f2e674bce227102c392f30b91c"
    path: "../../../sources/openai-pricing.md"
    read_on: 2026-11-11
  - id: source/openai-models
    retrieved: 2026-11-11T19:14:24Z
    snapshot_sha256: "01aeb9aec01d6f7bda174997f4b1b253c3204e0feeec3208984834872af9ed72"
    path: "../../../sources/openai-models.md"
    read_on: 2026-11-11
  - id: source/openai-deprecations
    retrieved: 2026-11-11T19:14:24Z
    snapshot_sha256: "2a671276f323e28edc503f9421caf94be3a1796028c2e996402dc28eb4813288"
    path: "../../../sources/openai-deprecations.md"
    read_on: 2026-11-11
links: [provider/openai]
unknowns: [released_on, retires_on, pricing.cached_input_write, pricing.effective_on, pricing.batch_input, pricing.batch_output]
schema: 1
provider: provider/openai
model_id: gpt-5.2
context_window: 400000
max_output: 128000
input_modalities: [text, image]
output_modalities: [text]
released_on: null
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: null
    unit: per_million_tokens
    currency: USD
    input: "1.75"
    cached_input_read: "0.175"
    cached_input_write: null
    output: "14.00"
    batch_input: "0.875"
    batch_output: "7.00"
    effective_on: null
  - surface: api
    tier: flex
    condition: null
    unit: per_million_tokens
    currency: USD
    input: "0.875"
    cached_input_read: "0.0875"
    cached_input_write: null
    output: "7.00"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: fast
    condition: null
    unit: per_million_tokens
    currency: USD
    input: "3.50"
    cached_input_read: "0.35"
    cached_input_write: null
    output: "28.00"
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
  - change: "2026-11-12"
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
| Maximum input tokens | not stated on the model page, which gives the context window and maximum output only |
| Snapshots | gpt-5.2-2025-12-11 |
| Lifecycle | not on the deprecations page on 2026-11-11 |

A null price field is a price the page does not list for that line.
