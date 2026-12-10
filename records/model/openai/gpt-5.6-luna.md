---
id: model/openai/gpt-5.6-luna
type: model
title: GPT-5.6 Luna
summary: "GPT-5.6 Luna (gpt-5.6-luna): context 1,050,000 tokens, output up to 128,000, 0.20/1.20 USD per million input/output tokens, active."
aliases: [gpt-5.6 luna, gpt-5.6-luna]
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
unknowns: [released_on, retires_on, pricing.effective_on, pricing.batch_input, pricing.batch_output]
schema: 1
provider: provider/openai
model_id: gpt-5.6-luna
context_window: 1050000
max_output: 128000
input_modalities: [text, image]
output_modalities: [text]
released_on: null
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "0.20"
    cached_input_read: "0.02"
    cached_input_write: "0.25"
    output: "1.20"
    batch_input: "0.10"
    batch_output: "0.60"
    effective_on: null
  - surface: api
    tier: long-context
    condition: Input over 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "0.40"
    cached_input_read: "0.04"
    cached_input_write: "0.50"
    output: "1.80"
    batch_input: "0.20"
    batch_output: "0.90"
    effective_on: null
  - surface: api
    tier: flex
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "0.10"
    cached_input_read: "0.01"
    cached_input_write: "0.125"
    output: "0.60"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: flex
    condition: Input over 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "0.20"
    cached_input_read: "0.02"
    cached_input_write: "0.25"
    output: "0.90"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: fast
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "0.40"
    cached_input_read: "0.04"
    cached_input_write: "0.50"
    output: "2.40"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: fast
    condition: Input over 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "0.80"
    cached_input_read: "0.08"
    cached_input_write: "1.00"
    output: "3.60"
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
| 12-hour cache write | twice the 30-minute write on every line that lists one |
| Maximum input tokens | 922,000 |
| Lifecycle | not on the deprecations page on 2026-11-11 |

A null price field is a price the page does not list for that line.
