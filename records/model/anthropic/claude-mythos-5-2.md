---
id: model/anthropic/claude-mythos-5-2
type: model
title: Claude Mythos 5.2
summary: "Claude Mythos 5.2 (claude-mythos-5-2): context 1,000,000 tokens, output up to 128,000, 8/40 USD per million input/output tokens, active."
aliases: [claude mythos 5.2, mythos 5.2, claude-mythos-5-2]
status: current
observed_on: 2026-11-11
sources:
  - id: source/anthropic-pricing
    retrieved: 2026-11-11T19:14:05Z
    snapshot_sha256: "2b2bd28b8868e5b84e6f13b5e31d5e17a2fd36b091476f0c6c3495d32b725788"
    path: "../../../sources/anthropic-pricing.md"
    read_on: 2026-11-11
  - id: source/anthropic-models
    retrieved: 2026-11-11T19:14:14Z
    snapshot_sha256: "01117ea1ab6e51eac2c9e18a728569eff81a91cc95a3c4ff01c79e7a8a9cd9bf"
    path: "../../../sources/anthropic-models.md"
    read_on: 2026-11-11
  - id: source/anthropic-deprecations
    retrieved: 2026-11-11T19:14:16Z
    snapshot_sha256: "edc665a0e5329bea296a9a9c9cc3129f572c1e1c5935602f556d08519855ce5b"
    path: "../../../sources/anthropic-deprecations.md"
    read_on: 2026-11-11
links: [provider/anthropic]
unknowns: [retires_on, pricing.effective_on, pricing.cached_input_read, pricing.cached_input_write, pricing.batch_input, pricing.batch_output]
schema: 1
provider: provider/anthropic
model_id: claude-mythos-5-2
context_window: 1000000
max_output: 128000
input_modalities: [text, image]
output_modalities: [text]
released_on: 2026-11-09
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: null
    unit: per_million_tokens
    currency: USD
    input: "8"
    cached_input_read: "0.20"
    cached_input_write: "10"
    output: "40"
    batch_input: "4"
    batch_output: "20"
    effective_on: null
  - surface: api
    tier: fast
    condition: Fast mode
    unit: per_million_tokens
    currency: USD
    input: "16"
    cached_input_read: null
    cached_input_write: null
    output: "80"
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
| 1-hour cache write | 16 USD per million tokens |
| Retirement | not sooner than 2027-11-09 |
| Availability | organisations verified through an Anthropic verification program only |
| Batch output limit | not stated; the 300K batch beta on the models page lists no Fable or Mythos model |
| US-only inference | 1.1x every token price |

A null price field is a price the page does not list for that line.
