---
id: model/anthropic/claude-opus-4-8
type: model
title: Claude Opus 4.8
summary: "Claude Opus 4.8 (claude-opus-4-8): context 1,000,000 tokens, output up to 128,000, 5/25 USD per million input/output tokens, active."
aliases: [claude opus 4.8, opus 4.8, claude-opus-4-8]
status: current
observed_on: 2026-12-23
sources:
  - id: source/anthropic-pricing
    retrieved: 2026-12-23T21:00:38Z
    snapshot_sha256: "2522d65996fa86058cf0afee9c8e5661254f31a2ce7074fd2a90b1bb74b80192"
    path: "../../../sources/anthropic-pricing.md"
    read_on: 2026-12-23
  - id: source/anthropic-models
    retrieved: 2026-12-23T21:00:39Z
    snapshot_sha256: "fef7fdfa9c7c70d002829963b19dc8b8a9e2a28045e3c186570e4d63c1514aaf"
    path: "../../../sources/anthropic-models.md"
    read_on: 2026-12-23
  - id: source/anthropic-deprecations
    retrieved: 2026-12-23T21:00:39Z
    snapshot_sha256: "b025a8144b7fe5b5483fad34ce0635b8c81cd65cfb463d635d2bd31cd47be42f"
    path: "../../../sources/anthropic-deprecations.md"
    read_on: 2026-12-23
links: [provider/anthropic]
unknowns: [retires_on, pricing.effective_on]
schema: 1
provider: provider/anthropic
model_id: claude-opus-4-8
context_window: 1000000
max_output: 128000
input_modalities: [text, image]
output_modalities: [text]
released_on: 2026-05-28
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: null
    unit: per_million_tokens
    currency: USD
    input: "5"
    cached_input_read: "0.50"
    cached_input_write: "6.25"
    output: "25"
    batch_input: "2.50"
    batch_output: "12.50"
    effective_on: null
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-23"
provenance:
  - change: "2026-12-23"
    written:
      by: writing-agent
      model: "claude-opus-5-6"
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
| 1-hour cache write | 10 USD per million tokens |
| Retirement | not sooner than 2027-05-28 |
| Batch output limit | 300K tokens with a beta header |
| Fast mode | not in the Fast mode table of the pricing page on 2026-12-23; it was on 2026-11-11 |
| US-only inference | 1.1x every token price |
