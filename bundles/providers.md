# Bundle: providers

Whole records of type provider in id order, 5 records from provider/anthropic to provider/runpod. Each record follows a heading that names its id, as its file reads in this release; a relative link in a record is relative to that file.

## provider/anthropic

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

## provider/deepseek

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

## provider/google

---
id: provider/google
type: provider
title: Google (Gemini Developer API)
summary: "Google as provider of the Gemini Developer API: its official pricing, models and deprecations pages in Google AI Studio."
aliases: [gemini api, google ai studio, gemini developer api]
status: current
observed_on: 2026-11-11
sources:
  - id: source/google-gemini-pricing
    retrieved: 2026-11-11T19:14:25Z
    snapshot_sha256: "89f037b1c010dd52bd32dac24f16f58a47bdb8f3a201b3c5a238827bb1bebca5"
    path: "../../sources/google-gemini-pricing.md"
    read_on: 2026-11-11
  - id: source/google-gemini-models
    retrieved: 2026-11-11T19:14:29Z
    snapshot_sha256: "03802294a5cdc4c8626c2795f1344a9b2305435e3a67d4ed9d6e924cd71d9cf8"
    path: "../../sources/google-gemini-models.md"
    read_on: 2026-11-11
  - id: source/google-gemini-deprecations
    retrieved: 2026-11-11T19:14:30Z
    snapshot_sha256: "d7e00a8daea3696e054a911e8997d826416a467c1b667189992d63e2ad933c0c"
    path: "../../sources/google-gemini-deprecations.md"
    read_on: 2026-11-11
links: []
unknowns: [pages.status]
schema: 1
name: Google
pages:
  pricing: https://aistudio.google.com/docs/pricing
  models: https://aistudio.google.com/docs/models
  deprecations: https://aistudio.google.com/docs/deprecations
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
| Batch API | 50 percent cost reduction, paid tier |
| Shutdown dates | the deprecations page lists the earliest possible dates |

No status page is watched, so pages.status is null.

## provider/openai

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

## provider/runpod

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
