---
id: model/openai/gpt-4o-mini-tts
type: model
title: GPT-4o mini TTS
summary: "GPT-4o mini TTS (gpt-4o-mini-tts), text to speech: 0.60 USD per million text input tokens, 12.00 per million audio output tokens; deprecated, shutdown 2027-01-06."
aliases: [gpt-4o-mini-tts, gpt-4o mini tts, gpt-4o-mini-tts-2025-03-20, gpt-4o-mini-tts-2025-12-15]
status: current
observed_on: 2026-12-15
sources:
  - id: source/openai-pricing
    retrieved: 2026-12-15T23:55:35Z
    snapshot_sha256: "82fc87052794ed0ebf9bfd16a1f72662e1104829fcdb1366b01fc50c83bcfb39"
    path: "../../../sources/openai-pricing.md"
    read_on: 2026-12-15
  - id: source/openai-deprecations
    retrieved: 2026-12-15T23:55:36Z
    snapshot_sha256: "46e1a3a2555c5b8391f2571716fa297c4eb35cfc2deb78e7e896f9893ab9fd4a"
    path: "../../../sources/openai-deprecations.md"
    read_on: 2026-12-15
links: [provider/openai]
unknowns: [context_window, max_output, released_on, pricing.input, pricing.cached_input_read, pricing.cached_input_write, pricing.output, pricing.batch_input, pricing.batch_output, pricing.effective_on]
schema: 1
provider: provider/openai
model_id: gpt-4o-mini-tts
context_window: null
max_output: null
input_modalities: [text]
output_modalities: [audio]
released_on: null
retires_on: 2027-01-06
lifecycle: deprecated
pricing:
  - surface: api
    tier: standard
    condition: "Text input tokens (the Text row of the speech table) and audio output tokens (its Audio row)."
    unit: per_million_tokens
    currency: USD
    input: "0.60"
    cached_input_read: null
    cached_input_write: null
    output: "12.00"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: per-character
    condition: "A price per 1,000 characters of input text, which the pricing page does not state for this model."
    unit: per_thousand_characters
    currency: USD
    input: null
    cached_input_read: null
    cached_input_write: null
    output: null
    batch_input: null
    batch_output: null
    effective_on: null
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-16"
provenance:
  - change: "2026-12-16"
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
| Pricing table | Speech and transcription, under Multimodal models, whose prices are per 1M tokens unless noted |
| Text input | 0.60 USD per 1M tokens |
| Audio output | 12.00 USD per 1M tokens |
| Estimated cost column | a dash, no value |
| Snapshots | gpt-4o-mini-tts-2025-03-20, gpt-4o-mini-tts-2025-12-15 |
| Lifecycle | deprecated; shutdown 2027-01-06, notice 2026-10-01, replacement gpt-realtime-2.1-mini |

A null price field is a price the page does not list for that line. The page gives no price per character for this model, and none is worked out here.
