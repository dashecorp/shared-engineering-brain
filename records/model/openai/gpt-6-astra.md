---
id: model/openai/gpt-6-astra
type: model
title: GPT-6 Astra
summary: "GPT-6 Astra (gpt-6-astra): context 1,050,000 tokens, output up to 128,000, 10.00/50.00 USD per million input/output tokens, active."
aliases: [gpt-6 astra, gpt-6-astra]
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
model_id: gpt-6-astra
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
    input: "10.00"
    cached_input_read: "1.00"
    cached_input_write: "12.50"
    output: "50.00"
    batch_input: "5.00"
    batch_output: "25.00"
    effective_on: null
  - surface: api
    tier: long-context
    condition: Input over 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "20.00"
    cached_input_read: "2.00"
    cached_input_write: "25.00"
    output: "75.00"
    batch_input: "10.00"
    batch_output: "37.50"
    effective_on: null
  - surface: api
    tier: flex
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "5.00"
    cached_input_read: "0.50"
    cached_input_write: "6.25"
    output: "25.00"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: flex
    condition: Input over 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "10.00"
    cached_input_read: "1.00"
    cached_input_write: "12.50"
    output: "37.50"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: fast
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "20.00"
    cached_input_read: "2.00"
    cached_input_write: "25.00"
    output: "100.00"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: fast
    condition: Input over 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "40.00"
    cached_input_read: "4.00"
    cached_input_write: "50.00"
    output: "150.00"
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
---

| Fact | Value |
|---|---|
| 12-hour cache write | twice the 30-minute write on every line that lists one |
| Maximum input tokens | 922,000 |
| Lifecycle | not on the deprecations page on 2026-11-11 |
| Ultrafast, input up to 272K tokens | input USD 60.00, cached_input_read USD 6.00, cached_input_write USD 75.00, output USD 300.00, each per million tokens |
| Ultrafast, input over 272K tokens | input USD 120.00, cached_input_read USD 12.00, cached_input_write USD 150.00, output USD 450.00, each per million tokens |

A null price field is a price the page does not list for that line.
