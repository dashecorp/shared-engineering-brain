---
id: compute/runpod/b300-secure
type: compute
title: "Runpod B300, Secure Cloud"
summary: "Runpod B300 GPU Pod on Secure Cloud, on demand: 8.99 USD per hour (288 GB HBM3e, 251 GB RAM, 32 vCPUs)."
aliases: [b300, runpod b300, b300 secure cloud]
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
product: B300
hourly_rate: "8.99"
currency: USD
region: null
conditions: "On-demand GPU Pod on Secure Cloud; one GPU with 288 GB HBM3e, 251 GB RAM, 32 vCPUs."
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
| Hourly rate | 8.99 USD |
| Cloud | Secure Cloud |
| GPU | B300, 288 GB HBM3e, 251 GB RAM, 32 vCPUs |

The page gives no region for the rate; it describes Pods as spread over more than 30 regions.
