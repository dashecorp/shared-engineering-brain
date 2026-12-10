---
id: provider/deepseek
type: provider
title: DeepSeek
summary: "DeepSeek, provider of the DeepSeek API models: its models and pricing page and its change log, which holds model lifecycle news."
aliases: [deepseek api]
status: current
observed_on: 2026-11-11
sources:
  - id: source/deepseek-pricing
    retrieved: 2026-11-11T19:14:31Z
    snapshot_sha256: "56e59eb701b4507939580280e323b65db0f6adac3b0f55896e826678c72307d6"
    path: "../../sources/deepseek-pricing.md"
    read_on: 2026-11-11
  - id: source/deepseek-updates
    retrieved: 2026-11-11T19:14:31Z
    snapshot_sha256: "1ed926660b14d9f811a08c475afe9fb91e9b7a374403c144cb3c3d8360868958"
    path: "../../sources/deepseek-updates.md"
    read_on: 2026-11-11
links: []
unknowns: [pages.deprecations, pages.status]
schema: 1
name: DeepSeek
pages:
  pricing: https://api-docs.deepseek.com/quick_start/pricing
  models: https://api-docs.deepseek.com/quick_start/pricing
  deprecations: null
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
| Currency | USD on the English pricing page |
| Off-peak prices | half of the peak prices |
| Lifecycle | announced in the change log; there is no deprecations page |

The models and pricing are one page. No status page is watched, so pages.status is null.
