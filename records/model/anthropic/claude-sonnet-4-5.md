---
id: model/anthropic/claude-sonnet-4-5
type: model
title: Claude Sonnet 4.5
summary: "Claude Sonnet 4.5 (claude-sonnet-4-5-20250929): context 200,000 tokens, output up to 64,000, 3/15 USD per million input/output tokens, retired."
aliases: [claude sonnet 4.5, sonnet 4.5, claude-sonnet-4-5, claude-sonnet-4-5-20250929]
status: current
observed_on: 2026-12-23
sources:
  - id: source/anthropic-pricing
    retrieved: 2026-12-23T21:00:38Z
    snapshot_sha256: "2522d65996fa86058cf0afee9c8e5661254f31a2ce7074fd2a90b1bb74b80192"
    path: "../../../sources/anthropic-pricing.md"
    read_on: 2026-12-23
  - id: source/anthropic-models
    retrieved: 2026-11-11T19:14:14Z
    snapshot_sha256: "01117ea1ab6e51eac2c9e18a728569eff81a91cc95a3c4ff01c79e7a8a9cd9bf"
    path: "../../../sources/anthropic-models.md"
    read_on: 2026-11-11
  - id: source/anthropic-deprecations
    retrieved: 2026-12-23T21:00:39Z
    snapshot_sha256: "b025a8144b7fe5b5483fad34ce0635b8c81cd65cfb463d635d2bd31cd47be42f"
    path: "../../../sources/anthropic-deprecations.md"
    read_on: 2026-12-23
links: [provider/anthropic]
unknowns: [pricing.effective_on]
schema: 1
provider: provider/anthropic
model_id: claude-sonnet-4-5-20250929
context_window: 200000
max_output: 64000
input_modalities: [text, image]
output_modalities: [text]
released_on: 2025-09-29
retires_on: 2026-11-30
lifecycle: retired
pricing:
  - surface: api
    tier: standard
    condition: null
    unit: per_million_tokens
    currency: USD
    input: "3"
    cached_input_read: "0.30"
    cached_input_write: "3.75"
    output: "15"
    batch_input: "1.50"
    batch_output: "7.50"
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
| 1-hour cache write | 6 USD per million tokens |
| Deprecated on | 2026-09-30 |
| Availability | retired on the Claude API; the pricing page lists it as still offered on Amazon Bedrock (bedrock-runtime) |
