# Bundle: models, provider deepseek

Whole records of type model in id order, 2 records from model/deepseek/deepseek-flash to model/deepseek/deepseek-v4-pro. Each record follows a heading that names its id, as its file reads in this release; a relative link in a record is relative to that file.

## model/deepseek/deepseek-flash

---
id: model/deepseek/deepseek-flash
type: model
title: DeepSeek Flash
summary: "DeepSeek Flash (deepseek-flash): context not stated tokens, output up to 393,216, 0.15/0.6 USD per million input/output tokens, active."
aliases: [deepseek flash, deepseek-flash, deepseek v4.1 flash, deepseek-v4-flash, deepseek-v4-flash-vision-exp]
status: current
observed_on: 2026-11-11
sources:
  - id: source/deepseek-pricing
    retrieved: 2026-11-11T19:14:31Z
    snapshot_sha256: "56e59eb701b4507939580280e323b65db0f6adac3b0f55896e826678c72307d6"
    path: "../../../sources/deepseek-pricing.md"
    read_on: 2026-11-11
  - id: source/deepseek-chat-api
    retrieved: 2026-11-11T19:20:01Z
    snapshot_sha256: "bcd88886521e0bb18f7bbb2a7304b130dc6906ca84d8ed984b1612d1079e4474"
    path: "../../../sources/deepseek-chat-api.md"
    read_on: 2026-11-11
  - id: source/deepseek-updates
    retrieved: 2026-11-11T19:14:31Z
    snapshot_sha256: "1ed926660b14d9f811a08c475afe9fb91e9b7a374403c144cb3c3d8360868958"
    path: "../../../sources/deepseek-updates.md"
    read_on: 2026-11-11
  - id: source/deepseek-rate-limit
    retrieved: 2026-11-11T19:14:31Z
    snapshot_sha256: "6b1d2074dbb50c02c267adcccac1dcf6956caf0e89bf6b95472479dcc10d50c5"
    path: "../../../sources/deepseek-rate-limit.md"
    read_on: 2026-11-11
links: [provider/deepseek]
unknowns: [context_window, retires_on, pricing.cached_input_write, pricing.batch_input, pricing.batch_output, pricing.effective_on]
schema: 1
provider: provider/deepseek
model_id: deepseek-flash
context_window: null
max_output: 393216
input_modalities: [text, image]
output_modalities: [text]
released_on: 2026-09-10
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: off-peak
    condition: "Off-peak: all other hours, including weekends and Chinese public holidays"
    unit: per_million_tokens
    currency: USD
    input: "0.15"
    cached_input_read: "0.003"
    cached_input_write: null
    output: "0.6"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: peak
    condition: "Peak hours: 01:00 to 04:00 and 06:00 to 10:00 UTC, Monday to Friday, except Chinese public holidays"
    unit: per_million_tokens
    currency: USD
    input: "0.3"
    cached_input_read: "0.006"
    cached_input_write: null
    output: "1.2"
    batch_input: null
    batch_output: null
    effective_on: null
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
| Model version | DeepSeek-V4.1-Flash-1017 |
| Context length | 1M on the pricing page, with no exact token count |
| Maximum output | 384K on the pricing page; 393216 in the chat completion API reference |
| Concurrency limit | 2500 concurrent requests per account, from the rate limit page |
| Release | model name introduced with DeepSeek-V4.1-Flash on 2026-09-10; version 1017 from 2026-10-17 |
| Legacy names | deepseek-v4-flash and deepseek-v4-flash-vision-exp are accepted and served by this model at its price |

A null price field is a price the page does not list for that line.

## model/deepseek/deepseek-v4-pro

---
id: model/deepseek/deepseek-v4-pro
type: model
title: DeepSeek V4 Pro
summary: "DeepSeek V4 Pro (deepseek-v4-pro): context not stated tokens, output up to 393,216, 0.66/1.98 USD per million input/output tokens, active."
aliases: [deepseek v4 pro, deepseek-v4-pro]
status: current
observed_on: 2026-11-11
sources:
  - id: source/deepseek-pricing
    retrieved: 2026-11-11T19:14:31Z
    snapshot_sha256: "56e59eb701b4507939580280e323b65db0f6adac3b0f55896e826678c72307d6"
    path: "../../../sources/deepseek-pricing.md"
    read_on: 2026-11-11
  - id: source/deepseek-chat-api
    retrieved: 2026-11-11T19:20:01Z
    snapshot_sha256: "bcd88886521e0bb18f7bbb2a7304b130dc6906ca84d8ed984b1612d1079e4474"
    path: "../../../sources/deepseek-chat-api.md"
    read_on: 2026-11-11
  - id: source/deepseek-updates
    retrieved: 2026-11-11T19:14:31Z
    snapshot_sha256: "1ed926660b14d9f811a08c475afe9fb91e9b7a374403c144cb3c3d8360868958"
    path: "../../../sources/deepseek-updates.md"
    read_on: 2026-11-11
  - id: source/deepseek-rate-limit
    retrieved: 2026-11-11T19:14:31Z
    snapshot_sha256: "6b1d2074dbb50c02c267adcccac1dcf6956caf0e89bf6b95472479dcc10d50c5"
    path: "../../../sources/deepseek-rate-limit.md"
    read_on: 2026-11-11
links: [provider/deepseek]
unknowns: [context_window, retires_on, pricing.cached_input_write, pricing.batch_input, pricing.batch_output, pricing.effective_on]
schema: 1
provider: provider/deepseek
model_id: deepseek-v4-pro
context_window: null
max_output: 393216
input_modalities: [text]
output_modalities: [text]
released_on: 2026-08-13
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: off-peak
    condition: "Off-peak: all other hours, including weekends and Chinese public holidays"
    unit: per_million_tokens
    currency: USD
    input: "0.66"
    cached_input_read: "0.022"
    cached_input_write: null
    output: "1.98"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: peak
    condition: "Peak hours: 01:00 to 04:00 and 06:00 to 10:00 UTC, Monday to Friday, except Chinese public holidays"
    unit: per_million_tokens
    currency: USD
    input: "1.32"
    cached_input_read: "0.044"
    cached_input_write: null
    output: "3.96"
    batch_input: null
    batch_output: null
    effective_on: null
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
| Model version | DeepSeek-V4-Pro-0813 |
| Context length | 1M on the pricing page, with no exact token count |
| Maximum output | 384K on the pricing page; 393216 in the chat completion API reference |
| Concurrency limit | 500 concurrent requests per account, from the rate limit page |
| Release | general availability on 2026-08-13; a preview under this name from 2026-04-24 |
| Lifecycle | the change log of 2026-09-10 keeps API service after 2026-09-14, with the billing method unchanged and no end date given |

A null price field is a price the page does not list for that line.
