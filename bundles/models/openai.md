# Bundle: models, provider openai

Whole records of type model in id order, 15 records from model/openai/gpt-5.2 to model/openai/gpt-6.1-terra. Each record follows a heading that names its id, as its file reads in this release; a relative link in a record is relative to that file.

## model/openai/gpt-5.2

---
id: model/openai/gpt-5.2
type: model
title: GPT-5.2
summary: "GPT-5.2 (gpt-5.2): context 400,000 tokens, output up to 128,000, 1.75/14.00 USD per million input/output tokens, active."
aliases: [gpt-5.2, gpt-5.2-2025-12-11]
status: current
observed_on: 2026-11-11
sources:
  - id: source/openai-pricing
    retrieved: 2026-11-11T19:14:17Z
    snapshot_sha256: "084b6e8db82d03cd75bbecba019eb7f5f539c8f2e674bce227102c392f30b91c"
    path: "../../../sources/openai-pricing.md"
    read_on: 2026-11-11
  - id: source/openai-models
    retrieved: 2026-11-11T19:14:24Z
    snapshot_sha256: "01aeb9aec01d6f7bda174997f4b1b253c3204e0feeec3208984834872af9ed72"
    path: "../../../sources/openai-models.md"
    read_on: 2026-11-11
  - id: source/openai-deprecations
    retrieved: 2026-11-11T19:14:24Z
    snapshot_sha256: "2a671276f323e28edc503f9421caf94be3a1796028c2e996402dc28eb4813288"
    path: "../../../sources/openai-deprecations.md"
    read_on: 2026-11-11
links: [provider/openai]
unknowns: [released_on, retires_on, pricing.cached_input_write, pricing.effective_on, pricing.batch_input, pricing.batch_output]
schema: 1
provider: provider/openai
model_id: gpt-5.2
context_window: 400000
max_output: 128000
input_modalities: [text, image]
output_modalities: [text]
released_on: null
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: null
    unit: per_million_tokens
    currency: USD
    input: "1.75"
    cached_input_read: "0.175"
    cached_input_write: null
    output: "14.00"
    batch_input: "0.875"
    batch_output: "7.00"
    effective_on: null
  - surface: api
    tier: flex
    condition: null
    unit: per_million_tokens
    currency: USD
    input: "0.875"
    cached_input_read: "0.0875"
    cached_input_write: null
    output: "7.00"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: fast
    condition: null
    unit: per_million_tokens
    currency: USD
    input: "3.50"
    cached_input_read: "0.35"
    cached_input_write: null
    output: "28.00"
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
  - change: "2026-11-12"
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
| Maximum input tokens | not stated on the model page, which gives the context window and maximum output only |
| Snapshots | gpt-5.2-2025-12-11 |
| Lifecycle | not on the deprecations page on 2026-11-11 |

A null price field is a price the page does not list for that line.

## model/openai/gpt-5.2-pro

---
id: model/openai/gpt-5.2-pro
type: model
title: GPT-5.2 Pro
summary: "GPT-5.2 Pro (gpt-5.2-pro): context 400,000 tokens, output up to 128,000, 21.00/168.00 USD per million input/output tokens, active."
aliases: [gpt-5.2 pro, gpt-5.2-pro, gpt-5.2-pro-2025-12-11]
status: current
observed_on: 2026-11-11
sources:
  - id: source/openai-pricing
    retrieved: 2026-11-11T19:14:17Z
    snapshot_sha256: "084b6e8db82d03cd75bbecba019eb7f5f539c8f2e674bce227102c392f30b91c"
    path: "../../../sources/openai-pricing.md"
    read_on: 2026-11-11
  - id: source/openai-models
    retrieved: 2026-11-11T19:14:24Z
    snapshot_sha256: "01aeb9aec01d6f7bda174997f4b1b253c3204e0feeec3208984834872af9ed72"
    path: "../../../sources/openai-models.md"
    read_on: 2026-11-11
  - id: source/openai-deprecations
    retrieved: 2026-11-11T19:14:24Z
    snapshot_sha256: "2a671276f323e28edc503f9421caf94be3a1796028c2e996402dc28eb4813288"
    path: "../../../sources/openai-deprecations.md"
    read_on: 2026-11-11
links: [provider/openai]
unknowns: [released_on, retires_on, pricing.cached_input_read, pricing.cached_input_write, pricing.effective_on]
schema: 1
provider: provider/openai
model_id: gpt-5.2-pro
context_window: 400000
max_output: 128000
input_modalities: [text, image]
output_modalities: [text]
released_on: null
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: null
    unit: per_million_tokens
    currency: USD
    input: "21.00"
    cached_input_read: null
    cached_input_write: null
    output: "168.00"
    batch_input: "10.50"
    batch_output: "84.00"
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
  - change: "2026-11-12"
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
| Maximum input tokens | not stated on the model page, which gives the context window and maximum output only |
| Snapshots | gpt-5.2-pro-2025-12-11 |
| Lifecycle | not on the deprecations page on 2026-11-11 |

A null price field is a price the page does not list for that line.

## model/openai/gpt-5.4

---
id: model/openai/gpt-5.4
type: model
title: GPT-5.4
summary: "GPT-5.4 (gpt-5.4): context 1,050,000 tokens, output up to 128,000, 2.50/15.00 USD per million input/output tokens, active."
aliases: [gpt-5.4, gpt-5.4-2026-03-05]
status: current
observed_on: 2026-11-11
sources:
  - id: source/openai-pricing
    retrieved: 2026-11-11T19:14:17Z
    snapshot_sha256: "084b6e8db82d03cd75bbecba019eb7f5f539c8f2e674bce227102c392f30b91c"
    path: "../../../sources/openai-pricing.md"
    read_on: 2026-11-11
  - id: source/openai-models
    retrieved: 2026-11-11T19:14:24Z
    snapshot_sha256: "01aeb9aec01d6f7bda174997f4b1b253c3204e0feeec3208984834872af9ed72"
    path: "../../../sources/openai-models.md"
    read_on: 2026-11-11
  - id: source/openai-deprecations
    retrieved: 2026-11-11T19:14:24Z
    snapshot_sha256: "2a671276f323e28edc503f9421caf94be3a1796028c2e996402dc28eb4813288"
    path: "../../../sources/openai-deprecations.md"
    read_on: 2026-11-11
links: [provider/openai]
unknowns: [released_on, retires_on, pricing.cached_input_write, pricing.effective_on, pricing.batch_input, pricing.batch_output]
schema: 1
provider: provider/openai
model_id: gpt-5.4
context_window: 1050000
max_output: 128000
input_modalities: [text, image]
output_modalities: [text]
released_on: null
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "2.50"
    cached_input_read: "0.25"
    cached_input_write: null
    output: "15.00"
    batch_input: "1.25"
    batch_output: "7.50"
    effective_on: null
  - surface: api
    tier: long-context
    condition: Input over 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "5.00"
    cached_input_read: "0.50"
    cached_input_write: null
    output: "22.50"
    batch_input: "2.50"
    batch_output: "11.25"
    effective_on: null
  - surface: api
    tier: flex
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "1.25"
    cached_input_read: "0.13"
    cached_input_write: null
    output: "7.50"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: flex
    condition: Input over 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "2.50"
    cached_input_read: "0.25"
    cached_input_write: null
    output: "11.25"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: fast
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "5.00"
    cached_input_read: "0.50"
    cached_input_write: null
    output: "30.00"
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
  - change: "2026-11-12"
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
| Maximum input tokens | not stated on the model page, which gives the context window and maximum output only |
| Snapshots | gpt-5.4-2026-03-05 |
| Lifecycle | not on the deprecations page on 2026-11-11 |

A null price field is a price the page does not list for that line.

## model/openai/gpt-5.4-mini

---
id: model/openai/gpt-5.4-mini
type: model
title: GPT-5.4 Mini
summary: "GPT-5.4 Mini (gpt-5.4-mini): context 400,000 tokens, output up to 128,000, 0.75/4.50 USD per million input/output tokens, active."
aliases: [gpt-5.4 mini, gpt-5.4-mini, gpt-5.4-mini-2026-03-17]
status: current
observed_on: 2026-11-11
sources:
  - id: source/openai-pricing
    retrieved: 2026-11-11T19:14:17Z
    snapshot_sha256: "084b6e8db82d03cd75bbecba019eb7f5f539c8f2e674bce227102c392f30b91c"
    path: "../../../sources/openai-pricing.md"
    read_on: 2026-11-11
  - id: source/openai-models
    retrieved: 2026-11-11T19:14:24Z
    snapshot_sha256: "01aeb9aec01d6f7bda174997f4b1b253c3204e0feeec3208984834872af9ed72"
    path: "../../../sources/openai-models.md"
    read_on: 2026-11-11
  - id: source/openai-deprecations
    retrieved: 2026-11-11T19:14:24Z
    snapshot_sha256: "2a671276f323e28edc503f9421caf94be3a1796028c2e996402dc28eb4813288"
    path: "../../../sources/openai-deprecations.md"
    read_on: 2026-11-11
links: [provider/openai]
unknowns: [released_on, retires_on, pricing.cached_input_write, pricing.effective_on, pricing.batch_input, pricing.batch_output]
schema: 1
provider: provider/openai
model_id: gpt-5.4-mini
context_window: 400000
max_output: 128000
input_modalities: [text, image]
output_modalities: [text]
released_on: null
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: null
    unit: per_million_tokens
    currency: USD
    input: "0.75"
    cached_input_read: "0.075"
    cached_input_write: null
    output: "4.50"
    batch_input: "0.375"
    batch_output: "2.25"
    effective_on: null
  - surface: api
    tier: flex
    condition: null
    unit: per_million_tokens
    currency: USD
    input: "0.375"
    cached_input_read: "0.0375"
    cached_input_write: null
    output: "2.25"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: fast
    condition: null
    unit: per_million_tokens
    currency: USD
    input: "1.50"
    cached_input_read: "0.15"
    cached_input_write: null
    output: "9.00"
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
  - change: "2026-11-12"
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
| Maximum input tokens | 272,000 |
| Snapshots | gpt-5.4-mini-2026-03-17 |
| Lifecycle | not on the deprecations page on 2026-11-11 |

A null price field is a price the page does not list for that line.

## model/openai/gpt-5.4-pro

---
id: model/openai/gpt-5.4-pro
type: model
title: GPT-5.4 Pro
summary: "GPT-5.4 Pro (gpt-5.4-pro): context 1,050,000 tokens, output up to 128,000, 30.00/180.00 USD per million input/output tokens, active."
aliases: [gpt-5.4 pro, gpt-5.4-pro, gpt-5.4-pro-2026-03-05]
status: current
observed_on: 2026-11-11
sources:
  - id: source/openai-pricing
    retrieved: 2026-11-11T19:14:17Z
    snapshot_sha256: "084b6e8db82d03cd75bbecba019eb7f5f539c8f2e674bce227102c392f30b91c"
    path: "../../../sources/openai-pricing.md"
    read_on: 2026-11-11
  - id: source/openai-models
    retrieved: 2026-11-11T19:14:24Z
    snapshot_sha256: "01aeb9aec01d6f7bda174997f4b1b253c3204e0feeec3208984834872af9ed72"
    path: "../../../sources/openai-models.md"
    read_on: 2026-11-11
  - id: source/openai-deprecations
    retrieved: 2026-11-11T19:14:24Z
    snapshot_sha256: "2a671276f323e28edc503f9421caf94be3a1796028c2e996402dc28eb4813288"
    path: "../../../sources/openai-deprecations.md"
    read_on: 2026-11-11
links: [provider/openai]
unknowns: [released_on, retires_on, pricing.cached_input_read, pricing.cached_input_write, pricing.effective_on, pricing.batch_input, pricing.batch_output]
schema: 1
provider: provider/openai
model_id: gpt-5.4-pro
context_window: 1050000
max_output: 128000
input_modalities: [text, image]
output_modalities: [text]
released_on: null
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "30.00"
    cached_input_read: null
    cached_input_write: null
    output: "180.00"
    batch_input: "15.00"
    batch_output: "90.00"
    effective_on: null
  - surface: api
    tier: long-context
    condition: Input over 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "60.00"
    cached_input_read: null
    cached_input_write: null
    output: "270.00"
    batch_input: "30.00"
    batch_output: "135.00"
    effective_on: null
  - surface: api
    tier: flex
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "15.00"
    cached_input_read: null
    cached_input_write: null
    output: "90.00"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: flex
    condition: Input over 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "30.00"
    cached_input_read: null
    cached_input_write: null
    output: "135.00"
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
  - change: "2026-11-12"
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
| Maximum input tokens | not stated on the model page, which gives the context window and maximum output only |
| Snapshots | gpt-5.4-pro-2026-03-05 |
| Lifecycle | not on the deprecations page on 2026-11-11 |

A null price field is a price the page does not list for that line.

## model/openai/gpt-5.5

---
id: model/openai/gpt-5.5
type: model
title: GPT-5.5
summary: "GPT-5.5 (gpt-5.5): context 1,050,000 tokens, output up to 128,000, 5.00/30.00 USD per million input/output tokens, active."
aliases: [gpt-5.5, gpt-5.5-2026-04-23]
status: current
observed_on: 2026-11-11
sources:
  - id: source/openai-pricing
    retrieved: 2026-11-11T19:14:17Z
    snapshot_sha256: "084b6e8db82d03cd75bbecba019eb7f5f539c8f2e674bce227102c392f30b91c"
    path: "../../../sources/openai-pricing.md"
    read_on: 2026-11-11
  - id: source/openai-models
    retrieved: 2026-11-11T19:14:24Z
    snapshot_sha256: "01aeb9aec01d6f7bda174997f4b1b253c3204e0feeec3208984834872af9ed72"
    path: "../../../sources/openai-models.md"
    read_on: 2026-11-11
  - id: source/openai-deprecations
    retrieved: 2026-11-11T19:14:24Z
    snapshot_sha256: "2a671276f323e28edc503f9421caf94be3a1796028c2e996402dc28eb4813288"
    path: "../../../sources/openai-deprecations.md"
    read_on: 2026-11-11
links: [provider/openai]
unknowns: [released_on, retires_on, pricing.cached_input_write, pricing.effective_on, pricing.batch_input, pricing.batch_output]
schema: 1
provider: provider/openai
model_id: gpt-5.5
context_window: 1050000
max_output: 128000
input_modalities: [text, image]
output_modalities: [text]
released_on: null
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "5.00"
    cached_input_read: "0.50"
    cached_input_write: null
    output: "30.00"
    batch_input: "2.50"
    batch_output: "15.00"
    effective_on: null
  - surface: api
    tier: long-context
    condition: Input over 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "10.00"
    cached_input_read: "1.00"
    cached_input_write: null
    output: "45.00"
    batch_input: "5.00"
    batch_output: "22.50"
    effective_on: null
  - surface: api
    tier: flex
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "2.50"
    cached_input_read: "0.25"
    cached_input_write: null
    output: "15.00"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: flex
    condition: Input over 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "5.00"
    cached_input_read: "0.50"
    cached_input_write: null
    output: "22.50"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: fast
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "12.50"
    cached_input_read: "1.25"
    cached_input_write: null
    output: "75.00"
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
  - change: "2026-11-12"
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
| Maximum input tokens | not stated on the model page, which gives the context window and maximum output only |
| Snapshots | gpt-5.5-2026-04-23 |
| Lifecycle | not on the deprecations page on 2026-11-11 |

A null price field is a price the page does not list for that line.

## model/openai/gpt-5.5-pro

---
id: model/openai/gpt-5.5-pro
type: model
title: GPT-5.5 Pro
summary: "GPT-5.5 Pro (gpt-5.5-pro): context 1,050,000 tokens, output up to 128,000, 30.00/180.00 USD per million input/output tokens, active."
aliases: [gpt-5.5 pro, gpt-5.5-pro, gpt-5.5-pro-2026-04-23]
status: current
observed_on: 2026-11-11
sources:
  - id: source/openai-pricing
    retrieved: 2026-11-11T19:14:17Z
    snapshot_sha256: "084b6e8db82d03cd75bbecba019eb7f5f539c8f2e674bce227102c392f30b91c"
    path: "../../../sources/openai-pricing.md"
    read_on: 2026-11-11
  - id: source/openai-models
    retrieved: 2026-11-11T19:14:24Z
    snapshot_sha256: "01aeb9aec01d6f7bda174997f4b1b253c3204e0feeec3208984834872af9ed72"
    path: "../../../sources/openai-models.md"
    read_on: 2026-11-11
  - id: source/openai-deprecations
    retrieved: 2026-11-11T19:14:24Z
    snapshot_sha256: "2a671276f323e28edc503f9421caf94be3a1796028c2e996402dc28eb4813288"
    path: "../../../sources/openai-deprecations.md"
    read_on: 2026-11-11
links: [provider/openai]
unknowns: [released_on, retires_on, pricing.cached_input_read, pricing.cached_input_write, pricing.effective_on, pricing.batch_input, pricing.batch_output]
schema: 1
provider: provider/openai
model_id: gpt-5.5-pro
context_window: 1050000
max_output: 128000
input_modalities: [text, image]
output_modalities: [text]
released_on: null
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "30.00"
    cached_input_read: null
    cached_input_write: null
    output: "180.00"
    batch_input: "15.00"
    batch_output: "90.00"
    effective_on: null
  - surface: api
    tier: long-context
    condition: Input over 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "60.00"
    cached_input_read: null
    cached_input_write: null
    output: "270.00"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: flex
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "15.00"
    cached_input_read: null
    cached_input_write: null
    output: "90.00"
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
  - change: "2026-11-12"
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
| Maximum input tokens | not stated on the model page, which gives the context window and maximum output only |
| Snapshots | gpt-5.5-pro-2026-04-23 |
| Lifecycle | not on the deprecations page on 2026-11-11 |

A null price field is a price the page does not list for that line.

## model/openai/gpt-5.6-luna

---
id: model/openai/gpt-5.6-luna
type: model
title: GPT-5.6 Luna
summary: "GPT-5.6 Luna (gpt-5.6-luna): context 1,050,000 tokens, output up to 128,000, 0.20/1.20 USD per million input/output tokens, active."
aliases: [gpt-5.6 luna, gpt-5.6-luna]
status: current
observed_on: 2026-11-11
sources:
  - id: source/openai-pricing
    retrieved: 2026-11-11T19:14:17Z
    snapshot_sha256: "084b6e8db82d03cd75bbecba019eb7f5f539c8f2e674bce227102c392f30b91c"
    path: "../../../sources/openai-pricing.md"
    read_on: 2026-11-11
  - id: source/openai-models
    retrieved: 2026-11-11T19:14:24Z
    snapshot_sha256: "01aeb9aec01d6f7bda174997f4b1b253c3204e0feeec3208984834872af9ed72"
    path: "../../../sources/openai-models.md"
    read_on: 2026-11-11
  - id: source/openai-deprecations
    retrieved: 2026-11-11T19:14:24Z
    snapshot_sha256: "2a671276f323e28edc503f9421caf94be3a1796028c2e996402dc28eb4813288"
    path: "../../../sources/openai-deprecations.md"
    read_on: 2026-11-11
links: [provider/openai]
unknowns: [released_on, retires_on, pricing.effective_on, pricing.batch_input, pricing.batch_output]
schema: 1
provider: provider/openai
model_id: gpt-5.6-luna
context_window: 1050000
max_output: 128000
input_modalities: [text, image]
output_modalities: [text]
released_on: null
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "0.20"
    cached_input_read: "0.02"
    cached_input_write: "0.25"
    output: "1.20"
    batch_input: "0.10"
    batch_output: "0.60"
    effective_on: null
  - surface: api
    tier: long-context
    condition: Input over 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "0.40"
    cached_input_read: "0.04"
    cached_input_write: "0.50"
    output: "1.80"
    batch_input: "0.20"
    batch_output: "0.90"
    effective_on: null
  - surface: api
    tier: flex
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "0.10"
    cached_input_read: "0.01"
    cached_input_write: "0.125"
    output: "0.60"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: flex
    condition: Input over 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "0.20"
    cached_input_read: "0.02"
    cached_input_write: "0.25"
    output: "0.90"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: fast
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "0.40"
    cached_input_read: "0.04"
    cached_input_write: "0.50"
    output: "2.40"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: fast
    condition: Input over 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "0.80"
    cached_input_read: "0.08"
    cached_input_write: "1.00"
    output: "3.60"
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
| 12-hour cache write | twice the 30-minute write on every line that lists one |
| Maximum input tokens | 922,000 |
| Lifecycle | not on the deprecations page on 2026-11-11 |

A null price field is a price the page does not list for that line.

## model/openai/gpt-5.6-sol

---
id: model/openai/gpt-5.6-sol
type: model
title: GPT-5.6 Sol
summary: "GPT-5.6 Sol (gpt-5.6-sol): context 1,050,000 tokens, output up to 128,000, 4.00/20.00 USD per million input/output tokens, active."
aliases: [gpt-5.6 sol, gpt-5.6-sol]
status: current
observed_on: 2026-11-11
sources:
  - id: source/openai-pricing
    retrieved: 2026-11-11T19:14:17Z
    snapshot_sha256: "084b6e8db82d03cd75bbecba019eb7f5f539c8f2e674bce227102c392f30b91c"
    path: "../../../sources/openai-pricing.md"
    read_on: 2026-11-11
  - id: source/openai-models
    retrieved: 2026-11-11T19:14:24Z
    snapshot_sha256: "01aeb9aec01d6f7bda174997f4b1b253c3204e0feeec3208984834872af9ed72"
    path: "../../../sources/openai-models.md"
    read_on: 2026-11-11
  - id: source/openai-deprecations
    retrieved: 2026-11-11T19:14:24Z
    snapshot_sha256: "2a671276f323e28edc503f9421caf94be3a1796028c2e996402dc28eb4813288"
    path: "../../../sources/openai-deprecations.md"
    read_on: 2026-11-11
links: [provider/openai]
unknowns: [released_on, retires_on, pricing.effective_on, pricing.batch_input, pricing.batch_output]
schema: 1
provider: provider/openai
model_id: gpt-5.6-sol
context_window: 1050000
max_output: 128000
input_modalities: [text, image]
output_modalities: [text]
released_on: null
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "4.00"
    cached_input_read: "0.40"
    cached_input_write: "5.00"
    output: "20.00"
    batch_input: "2.00"
    batch_output: "10.00"
    effective_on: null
  - surface: api
    tier: long-context
    condition: Input over 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "8.00"
    cached_input_read: "0.80"
    cached_input_write: "10.00"
    output: "30.00"
    batch_input: "4.00"
    batch_output: "15.00"
    effective_on: null
  - surface: api
    tier: flex
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "2.00"
    cached_input_read: "0.20"
    cached_input_write: "2.50"
    output: "10.00"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: flex
    condition: Input over 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "4.00"
    cached_input_read: "0.40"
    cached_input_write: "5.00"
    output: "15.00"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: fast
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "8.00"
    cached_input_read: "0.80"
    cached_input_write: "10.00"
    output: "40.00"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: fast
    condition: Input over 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "16.00"
    cached_input_read: "1.60"
    cached_input_write: "20.00"
    output: "60.00"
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
---

| Fact | Value |
|---|---|
| 12-hour cache write | twice the 30-minute write on every line that lists one |
| Maximum input tokens | 922,000 |
| Lifecycle | not on the deprecations page on 2026-11-11 |
| Promotional pricing | available until 2026-11-30, per the pricing page |

A null price field is a price the page does not list for that line.

## model/openai/gpt-5.6-terra

---
id: model/openai/gpt-5.6-terra
type: model
title: GPT-5.6 Terra
summary: "GPT-5.6 Terra (gpt-5.6-terra): context 1,050,000 tokens, output up to 128,000, 2.00/12.00 USD per million input/output tokens, active."
aliases: [gpt-5.6 terra, gpt-5.6-terra]
status: current
observed_on: 2026-11-11
sources:
  - id: source/openai-pricing
    retrieved: 2026-11-11T19:14:17Z
    snapshot_sha256: "084b6e8db82d03cd75bbecba019eb7f5f539c8f2e674bce227102c392f30b91c"
    path: "../../../sources/openai-pricing.md"
    read_on: 2026-11-11
  - id: source/openai-models
    retrieved: 2026-11-11T19:14:24Z
    snapshot_sha256: "01aeb9aec01d6f7bda174997f4b1b253c3204e0feeec3208984834872af9ed72"
    path: "../../../sources/openai-models.md"
    read_on: 2026-11-11
  - id: source/openai-deprecations
    retrieved: 2026-11-11T19:14:24Z
    snapshot_sha256: "2a671276f323e28edc503f9421caf94be3a1796028c2e996402dc28eb4813288"
    path: "../../../sources/openai-deprecations.md"
    read_on: 2026-11-11
links: [provider/openai]
unknowns: [released_on, retires_on, pricing.effective_on, pricing.batch_input, pricing.batch_output]
schema: 1
provider: provider/openai
model_id: gpt-5.6-terra
context_window: 1050000
max_output: 128000
input_modalities: [text, image]
output_modalities: [text]
released_on: null
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "2.00"
    cached_input_read: "0.20"
    cached_input_write: "2.50"
    output: "12.00"
    batch_input: "1.00"
    batch_output: "6.00"
    effective_on: null
  - surface: api
    tier: long-context
    condition: Input over 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "4.00"
    cached_input_read: "0.40"
    cached_input_write: "5.00"
    output: "18.00"
    batch_input: "2.00"
    batch_output: "9.00"
    effective_on: null
  - surface: api
    tier: flex
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "1.00"
    cached_input_read: "0.10"
    cached_input_write: "1.25"
    output: "6.00"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: flex
    condition: Input over 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "2.00"
    cached_input_read: "0.20"
    cached_input_write: "2.50"
    output: "9.00"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: fast
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "4.00"
    cached_input_read: "0.40"
    cached_input_write: "5.00"
    output: "24.00"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: fast
    condition: Input over 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "8.00"
    cached_input_read: "0.80"
    cached_input_write: "10.00"
    output: "36.00"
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
| 12-hour cache write | twice the 30-minute write on every line that lists one |
| Maximum input tokens | 922,000 |
| Lifecycle | not on the deprecations page on 2026-11-11 |

A null price field is a price the page does not list for that line.

## model/openai/gpt-6-astra

---
id: model/openai/gpt-6-astra
type: model
title: GPT-6 Astra
summary: "GPT-6 Astra (gpt-6-astra): context 1,050,000 tokens, output up to 128,000, 10.00/50.00 USD per million input/output tokens, active."
aliases: [gpt-6 astra, gpt-6-astra]
status: current
observed_on: 2026-11-11
sources:
  - id: source/openai-pricing
    retrieved: 2026-11-11T19:14:17Z
    snapshot_sha256: "084b6e8db82d03cd75bbecba019eb7f5f539c8f2e674bce227102c392f30b91c"
    path: "../../../sources/openai-pricing.md"
    read_on: 2026-11-11
  - id: source/openai-models
    retrieved: 2026-11-11T19:14:24Z
    snapshot_sha256: "01aeb9aec01d6f7bda174997f4b1b253c3204e0feeec3208984834872af9ed72"
    path: "../../../sources/openai-models.md"
    read_on: 2026-11-11
  - id: source/openai-deprecations
    retrieved: 2026-11-11T19:14:24Z
    snapshot_sha256: "2a671276f323e28edc503f9421caf94be3a1796028c2e996402dc28eb4813288"
    path: "../../../sources/openai-deprecations.md"
    read_on: 2026-11-11
links: [provider/openai]
unknowns: [released_on, retires_on, pricing.effective_on, pricing.batch_input, pricing.batch_output]
schema: 1
provider: provider/openai
model_id: gpt-6-astra
context_window: 1050000
max_output: 128000
input_modalities: [text, image]
output_modalities: [text]
released_on: null
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "10.00"
    cached_input_read: "1.00"
    cached_input_write: "12.50"
    output: "50.00"
    batch_input: "5.00"
    batch_output: "25.00"
    effective_on: null
  - surface: api
    tier: long-context
    condition: Input over 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "20.00"
    cached_input_read: "2.00"
    cached_input_write: "25.00"
    output: "75.00"
    batch_input: "10.00"
    batch_output: "37.50"
    effective_on: null
  - surface: api
    tier: flex
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "5.00"
    cached_input_read: "0.50"
    cached_input_write: "6.25"
    output: "25.00"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: flex
    condition: Input over 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "10.00"
    cached_input_read: "1.00"
    cached_input_write: "12.50"
    output: "37.50"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: fast
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "20.00"
    cached_input_read: "2.00"
    cached_input_write: "25.00"
    output: "100.00"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: fast
    condition: Input over 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "40.00"
    cached_input_read: "4.00"
    cached_input_write: "50.00"
    output: "150.00"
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
---

| Fact | Value |
|---|---|
| 12-hour cache write | twice the 30-minute write on every line that lists one |
| Maximum input tokens | 922,000 |
| Lifecycle | not on the deprecations page on 2026-11-11 |
| Ultrafast, input up to 272K tokens | input USD 60.00, cached_input_read USD 6.00, cached_input_write USD 75.00, output USD 300.00, each per million tokens |
| Ultrafast, input over 272K tokens | input USD 120.00, cached_input_read USD 12.00, cached_input_write USD 150.00, output USD 450.00, each per million tokens |

A null price field is a price the page does not list for that line.

## model/openai/gpt-6-luna

---
id: model/openai/gpt-6-luna
type: model
title: GPT-6 Luna
summary: "GPT-6 Luna (gpt-6-luna): context 1,050,000 tokens, output up to 128,000, 0.10/0.50 USD per million input/output tokens, active."
aliases: [gpt-6 luna, gpt-6-luna]
status: current
observed_on: 2026-11-11
sources:
  - id: source/openai-pricing
    retrieved: 2026-11-11T19:14:17Z
    snapshot_sha256: "084b6e8db82d03cd75bbecba019eb7f5f539c8f2e674bce227102c392f30b91c"
    path: "../../../sources/openai-pricing.md"
    read_on: 2026-11-11
  - id: source/openai-models
    retrieved: 2026-11-11T19:14:24Z
    snapshot_sha256: "01aeb9aec01d6f7bda174997f4b1b253c3204e0feeec3208984834872af9ed72"
    path: "../../../sources/openai-models.md"
    read_on: 2026-11-11
  - id: source/openai-deprecations
    retrieved: 2026-11-11T19:14:24Z
    snapshot_sha256: "2a671276f323e28edc503f9421caf94be3a1796028c2e996402dc28eb4813288"
    path: "../../../sources/openai-deprecations.md"
    read_on: 2026-11-11
links: [provider/openai]
unknowns: [released_on, retires_on, pricing.effective_on, pricing.batch_input, pricing.batch_output]
schema: 1
provider: provider/openai
model_id: gpt-6-luna
context_window: 1050000
max_output: 128000
input_modalities: [text, image]
output_modalities: [text]
released_on: null
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "0.10"
    cached_input_read: "0.01"
    cached_input_write: "0.125"
    output: "0.50"
    batch_input: "0.05"
    batch_output: "0.25"
    effective_on: null
  - surface: api
    tier: long-context
    condition: Input over 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "0.20"
    cached_input_read: "0.02"
    cached_input_write: "0.25"
    output: "0.75"
    batch_input: "0.10"
    batch_output: "0.375"
    effective_on: null
  - surface: api
    tier: flex
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "0.05"
    cached_input_read: "0.005"
    cached_input_write: "0.0625"
    output: "0.25"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: flex
    condition: Input over 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "0.10"
    cached_input_read: "0.01"
    cached_input_write: "0.125"
    output: "0.375"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: fast
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "0.20"
    cached_input_read: "0.02"
    cached_input_write: "0.25"
    output: "1.00"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: fast
    condition: Input over 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "0.40"
    cached_input_read: "0.04"
    cached_input_write: "0.50"
    output: "1.50"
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
| 12-hour cache write | twice the 30-minute write on every line that lists one |
| Maximum input tokens | 922,000 |
| Lifecycle | not on the deprecations page on 2026-11-11 |

A null price field is a price the page does not list for that line.

## model/openai/gpt-6-sol

---
id: model/openai/gpt-6-sol
type: model
title: GPT-6 Sol
summary: "GPT-6 Sol (gpt-6-sol): context 1,050,000 tokens, output up to 128,000, 2.00/10.00 USD per million input/output tokens, active."
aliases: [gpt-6 sol, gpt-6-sol]
status: current
observed_on: 2026-11-11
sources:
  - id: source/openai-pricing
    retrieved: 2026-11-11T19:14:17Z
    snapshot_sha256: "084b6e8db82d03cd75bbecba019eb7f5f539c8f2e674bce227102c392f30b91c"
    path: "../../../sources/openai-pricing.md"
    read_on: 2026-11-11
  - id: source/openai-models
    retrieved: 2026-11-11T19:14:24Z
    snapshot_sha256: "01aeb9aec01d6f7bda174997f4b1b253c3204e0feeec3208984834872af9ed72"
    path: "../../../sources/openai-models.md"
    read_on: 2026-11-11
  - id: source/openai-deprecations
    retrieved: 2026-11-11T19:14:24Z
    snapshot_sha256: "2a671276f323e28edc503f9421caf94be3a1796028c2e996402dc28eb4813288"
    path: "../../../sources/openai-deprecations.md"
    read_on: 2026-11-11
links: [provider/openai]
unknowns: [released_on, retires_on, pricing.effective_on, pricing.batch_input, pricing.batch_output]
schema: 1
provider: provider/openai
model_id: gpt-6-sol
context_window: 1050000
max_output: 128000
input_modalities: [text, image]
output_modalities: [text]
released_on: null
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "2.00"
    cached_input_read: "0.20"
    cached_input_write: "2.50"
    output: "10.00"
    batch_input: "1.00"
    batch_output: "5.00"
    effective_on: null
  - surface: api
    tier: long-context
    condition: Input over 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "4.00"
    cached_input_read: "0.40"
    cached_input_write: "5.00"
    output: "15.00"
    batch_input: "2.00"
    batch_output: "7.50"
    effective_on: null
  - surface: api
    tier: flex
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "1.00"
    cached_input_read: "0.10"
    cached_input_write: "1.25"
    output: "5.00"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: flex
    condition: Input over 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "2.00"
    cached_input_read: "0.20"
    cached_input_write: "2.50"
    output: "7.50"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: fast
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "4.00"
    cached_input_read: "0.40"
    cached_input_write: "5.00"
    output: "20.00"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: fast
    condition: Input over 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "8.00"
    cached_input_read: "0.80"
    cached_input_write: "10.00"
    output: "30.00"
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
| 12-hour cache write | twice the 30-minute write on every line that lists one |
| Maximum input tokens | 922,000 |
| Lifecycle | not on the deprecations page on 2026-11-11 |

A null price field is a price the page does not list for that line.

## model/openai/gpt-6.1-sol

---
id: model/openai/gpt-6.1-sol
type: model
title: GPT-6.1 Sol
summary: "GPT-6.1 Sol (gpt-6.1-sol): context 1,050,000 tokens, output up to 128,000, 2.00/10.00 USD per million input/output tokens, active."
aliases: [gpt-6.1 sol, gpt-6.1-sol]
status: current
observed_on: 2026-11-11
sources:
  - id: source/openai-pricing
    retrieved: 2026-11-11T19:14:17Z
    snapshot_sha256: "084b6e8db82d03cd75bbecba019eb7f5f539c8f2e674bce227102c392f30b91c"
    path: "../../../sources/openai-pricing.md"
    read_on: 2026-11-11
  - id: source/openai-models
    retrieved: 2026-11-11T19:14:24Z
    snapshot_sha256: "01aeb9aec01d6f7bda174997f4b1b253c3204e0feeec3208984834872af9ed72"
    path: "../../../sources/openai-models.md"
    read_on: 2026-11-11
  - id: source/openai-deprecations
    retrieved: 2026-11-11T19:14:24Z
    snapshot_sha256: "2a671276f323e28edc503f9421caf94be3a1796028c2e996402dc28eb4813288"
    path: "../../../sources/openai-deprecations.md"
    read_on: 2026-11-11
links: [provider/openai]
unknowns: [released_on, retires_on, pricing.effective_on, pricing.batch_input, pricing.batch_output]
schema: 1
provider: provider/openai
model_id: gpt-6.1-sol
context_window: 1050000
max_output: 128000
input_modalities: [text, image]
output_modalities: [text]
released_on: null
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "2.00"
    cached_input_read: "0.10"
    cached_input_write: "2.50"
    output: "10.00"
    batch_input: "1.00"
    batch_output: "5.00"
    effective_on: null
  - surface: api
    tier: long-context
    condition: Input over 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "4.00"
    cached_input_read: "0.20"
    cached_input_write: "5.00"
    output: "15.00"
    batch_input: "2.00"
    batch_output: "7.50"
    effective_on: null
  - surface: api
    tier: flex
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "1.00"
    cached_input_read: "0.05"
    cached_input_write: "1.25"
    output: "5.00"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: flex
    condition: Input over 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "2.00"
    cached_input_read: "0.10"
    cached_input_write: "2.50"
    output: "7.50"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: fast
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "4.00"
    cached_input_read: "0.20"
    cached_input_write: "5.00"
    output: "20.00"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: fast
    condition: Input over 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "8.00"
    cached_input_read: "0.40"
    cached_input_write: "10.00"
    output: "30.00"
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
---

| Fact | Value |
|---|---|
| 12-hour cache write | twice the 30-minute write on every line that lists one |
| Maximum input tokens | 922,000 |
| Lifecycle | not on the deprecations page on 2026-11-11 |
| Ultrafast, input up to 272K tokens | input USD 12.00, cached_input_read USD 0.60, cached_input_write USD 15.00, output USD 60.00, each per million tokens |
| Ultrafast, input over 272K tokens | input USD 24.00, cached_input_read USD 1.20, cached_input_write USD 30.00, output USD 90.00, each per million tokens |

A null price field is a price the page does not list for that line.

## model/openai/gpt-6.1-terra

---
id: model/openai/gpt-6.1-terra
type: model
title: GPT-6.1 Terra
summary: "GPT-6.1 Terra (gpt-6.1-terra): context 1,050,000 tokens, output up to 128,000, 1.00/5.00 USD per million input/output tokens, active."
aliases: [gpt-6.1 terra, gpt-6.1-terra]
status: current
observed_on: 2026-11-11
sources:
  - id: source/openai-pricing
    retrieved: 2026-11-11T19:14:17Z
    snapshot_sha256: "084b6e8db82d03cd75bbecba019eb7f5f539c8f2e674bce227102c392f30b91c"
    path: "../../../sources/openai-pricing.md"
    read_on: 2026-11-11
  - id: source/openai-models
    retrieved: 2026-11-11T19:14:24Z
    snapshot_sha256: "01aeb9aec01d6f7bda174997f4b1b253c3204e0feeec3208984834872af9ed72"
    path: "../../../sources/openai-models.md"
    read_on: 2026-11-11
  - id: source/openai-deprecations
    retrieved: 2026-11-11T19:14:24Z
    snapshot_sha256: "2a671276f323e28edc503f9421caf94be3a1796028c2e996402dc28eb4813288"
    path: "../../../sources/openai-deprecations.md"
    read_on: 2026-11-11
links: [provider/openai]
unknowns: [released_on, retires_on, pricing.effective_on, pricing.batch_input, pricing.batch_output]
schema: 1
provider: provider/openai
model_id: gpt-6.1-terra
context_window: 1050000
max_output: 128000
input_modalities: [text, image]
output_modalities: [text]
released_on: null
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "1.00"
    cached_input_read: "0.05"
    cached_input_write: "1.25"
    output: "5.00"
    batch_input: "0.50"
    batch_output: "2.50"
    effective_on: null
  - surface: api
    tier: long-context
    condition: Input over 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "2.00"
    cached_input_read: "0.10"
    cached_input_write: "2.50"
    output: "7.50"
    batch_input: "1.00"
    batch_output: "3.75"
    effective_on: null
  - surface: api
    tier: flex
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "0.50"
    cached_input_read: "0.025"
    cached_input_write: "0.625"
    output: "2.50"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: flex
    condition: Input over 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "1.00"
    cached_input_read: "0.05"
    cached_input_write: "1.25"
    output: "3.75"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: fast
    condition: Input up to 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "2.00"
    cached_input_read: "0.10"
    cached_input_write: "2.50"
    output: "10.00"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: fast
    condition: Input over 272K tokens
    unit: per_million_tokens
    currency: USD
    input: "4.00"
    cached_input_read: "0.20"
    cached_input_write: "5.00"
    output: "15.00"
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
| 12-hour cache write | twice the 30-minute write on every line that lists one |
| Maximum input tokens | 922,000 |
| Lifecycle | not on the deprecations page on 2026-11-11 |

A null price field is a price the page does not list for that line.
