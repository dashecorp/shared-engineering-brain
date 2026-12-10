---
id: provider/anthropic
type: provider
title: Anthropic
summary: "Anthropic, provider of the Claude models: its official pricing, models and deprecations pages for the Claude API."
aliases: [claude api, anthropic api]
status: current
observed_on: 2026-11-11
sources:
  - id: source/anthropic-pricing
    retrieved: 2026-11-11T19:14:05Z
    snapshot_sha256: "2b2bd28b8868e5b84e6f13b5e31d5e17a2fd36b091476f0c6c3495d32b725788"
    path: "../../sources/anthropic-pricing.md"
    read_on: 2026-11-11
  - id: source/anthropic-models
    retrieved: 2026-11-11T19:14:14Z
    snapshot_sha256: "01117ea1ab6e51eac2c9e18a728569eff81a91cc95a3c4ff01c79e7a8a9cd9bf"
    path: "../../sources/anthropic-models.md"
    read_on: 2026-11-11
  - id: source/anthropic-deprecations
    retrieved: 2026-11-11T19:14:16Z
    snapshot_sha256: "edc665a0e5329bea296a9a9c9cc3129f572c1e1c5935602f556d08519855ce5b"
    path: "../../sources/anthropic-deprecations.md"
    read_on: 2026-11-11
links: []
unknowns: [pages.status]
schema: 1
name: Anthropic
pages:
  pricing: https://platform.claude.com/docs/en/about-claude/pricing
  models: https://platform.claude.com/docs/en/models/overview
  deprecations: https://platform.claude.com/docs/en/about-claude/model-deprecations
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
| Batch API | 50 percent off input and output |
| Lifecycle dates | apply to Anthropic-operated platforms; partner clouds set their own |

No status page is watched, so pages.status is null.
