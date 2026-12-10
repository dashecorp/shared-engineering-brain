---
id: compute/runpod/h100-nvl-community
type: compute
title: "Runpod H100 NVL, Community Cloud"
summary: "Runpod H100 NVL GPU Pod on Community Cloud, on demand: 2.59 USD per hour (94 GB VRAM, 94 GB RAM, 16 vCPUs)."
aliases: [h100 nvl, runpod h100 nvl, h100 nvl community cloud]
status: current
observed_on: 2026-11-11
sources:
  - id: source/runpod-pricing
    retrieved: 2026-11-11T19:14:32Z
    snapshot_sha256: "dd687c51c81cc55dd552641b486096e58a875f24259287e265a52eb162fe933e"
    path: "../../../sources/runpod-pricing.md"
    read_on: 2026-11-11
links: [provider/runpod]
unknowns: [region]
schema: 1
provider: provider/runpod
product: H100 NVL
hourly_rate: "2.59"
currency: USD
region: null
conditions: "On-demand GPU Pod on Community Cloud; one GPU with 94 GB VRAM, 94 GB RAM, 16 vCPUs."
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
| Hourly rate | 2.59 USD |
| Cloud | Community Cloud |
| GPU | H100 NVL, 94 GB VRAM, 94 GB RAM, 16 vCPUs |

The page gives no region for the rate; it describes Pods as spread over more than 30 regions.
