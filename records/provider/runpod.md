---
id: provider/runpod
type: provider
title: Runpod
summary: "Runpod, a GPU cloud: its pricing page lists on-demand GPU Pod rates per GPU type for Secure Cloud and Community Cloud."
aliases: [runpod.io, runpod gpu cloud]
status: current
observed_on: 2026-11-11
sources:
  - id: source/runpod-pricing
    retrieved: 2026-11-11T19:14:32Z
    snapshot_sha256: "dd687c51c81cc55dd552641b486096e58a875f24259287e265a52eb162fe933e"
    path: "../../sources/runpod-pricing.md"
    read_on: 2026-11-11
links: []
unknowns: [pages.models, pages.deprecations, pages.status]
schema: 1
name: Runpod
pages:
  pricing: https://www.runpod.io/pricing
  models: null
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
| Currency | USD per hour |
| Clouds | Secure Cloud and Community Cloud, on demand |

Runpod has no models or deprecations page, and no status page is watched, so those pages are null.
