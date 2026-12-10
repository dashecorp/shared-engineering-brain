---
id: provider/openai
type: provider
title: OpenAI
summary: "OpenAI, provider of the GPT models: its official pricing, models and deprecations pages for the OpenAI API."
aliases: [openai api]
status: current
observed_on: 2026-11-11
sources:
  - id: source/openai-pricing
    retrieved: 2026-11-11T19:14:17Z
    snapshot_sha256: "084b6e8db82d03cd75bbecba019eb7f5f539c8f2e674bce227102c392f30b91c"
    path: "../../sources/openai-pricing.md"
    read_on: 2026-11-11
  - id: source/openai-models
    retrieved: 2026-11-11T19:14:24Z
    snapshot_sha256: "01aeb9aec01d6f7bda174997f4b1b253c3204e0feeec3208984834872af9ed72"
    path: "../../sources/openai-models.md"
    read_on: 2026-11-11
  - id: source/openai-deprecations
    retrieved: 2026-11-11T19:14:24Z
    snapshot_sha256: "2a671276f323e28edc503f9421caf94be3a1796028c2e996402dc28eb4813288"
    path: "../../sources/openai-deprecations.md"
    read_on: 2026-11-11
links: []
unknowns: [pages.status]
schema: 1
name: OpenAI
pages:
  pricing: https://developers.openai.com/api/docs/pricing
  models: https://developers.openai.com/api/docs/models
  deprecations: https://developers.openai.com/api/docs/deprecations
  status: null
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
| Currency | USD, per million tokens |
| Short and long context | up to 272K input tokens, and over 272K |
| Regional processing | 10 percent uplift for models released on or after 2026-03-05 |
| Fast mode | the former name of this tier was priority processing, renamed on 2026-07-30 |

No status page is watched, so pages.status is null.
