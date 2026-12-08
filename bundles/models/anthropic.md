# Bundle: models, provider anthropic

Whole records of type model in id order, 21 records from model/anthropic/claude-fable-5 to model/anthropic/claude-sonnet-5-5. Each record follows a heading that names its id, as its file reads in this release; a relative link in a record is relative to that file.

## model/anthropic/claude-fable-5

---
id: model/anthropic/claude-fable-5
type: model
title: Claude Fable 5
summary: "Claude Fable 5 (claude-fable-5): context 1,000,000 tokens, output up to 128,000, 10/50 USD per million input/output tokens, active."
aliases: [claude fable 5, fable 5, claude-fable-5]
status: current
observed_on: 2026-11-11
sources:
  - id: source/anthropic-pricing
    retrieved: 2026-11-11T19:14:05Z
    snapshot_sha256: "2b2bd28b8868e5b84e6f13b5e31d5e17a2fd36b091476f0c6c3495d32b725788"
  - id: source/anthropic-models
    retrieved: 2026-11-11T19:14:14Z
    snapshot_sha256: "01117ea1ab6e51eac2c9e18a728569eff81a91cc95a3c4ff01c79e7a8a9cd9bf"
  - id: source/anthropic-deprecations
    retrieved: 2026-11-11T19:14:16Z
    snapshot_sha256: "edc665a0e5329bea296a9a9c9cc3129f572c1e1c5935602f556d08519855ce5b"
links: [provider/anthropic]
unknowns: [retires_on, pricing.effective_on]
schema: 1
provider: provider/anthropic
model_id: claude-fable-5
context_window: 1000000
max_output: 128000
input_modalities: [text, image]
output_modalities: [text]
released_on: 2026-06-09
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: null
    unit: per_million_tokens
    currency: USD
    input: "10"
    cached_input_read: "1"
    cached_input_write: "12.50"
    output: "50"
    batch_input: "5"
    batch_output: "25"
    effective_on: null
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-11-11"
provenance:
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
| 1-hour cache write | 20 USD per million tokens |
| Retirement | not sooner than 2027-06-09 |
| Batch output limit | not stated; the 300K batch beta on the models page lists no Fable or Mythos model |
| US-only inference | 1.1x every token price |

## model/anthropic/claude-fable-5-1

---
id: model/anthropic/claude-fable-5-1
type: model
title: Claude Fable 5.1
summary: "Claude Fable 5.1 (claude-fable-5-1): context 1,000,000 tokens, output up to 128,000, 10/50 USD per million input/output tokens, active."
aliases: [claude fable 5.1, fable 5.1, claude-fable-5-1]
status: current
observed_on: 2026-11-11
sources:
  - id: source/anthropic-pricing
    retrieved: 2026-11-11T19:14:05Z
    snapshot_sha256: "2b2bd28b8868e5b84e6f13b5e31d5e17a2fd36b091476f0c6c3495d32b725788"
  - id: source/anthropic-models
    retrieved: 2026-11-11T19:14:14Z
    snapshot_sha256: "01117ea1ab6e51eac2c9e18a728569eff81a91cc95a3c4ff01c79e7a8a9cd9bf"
  - id: source/anthropic-deprecations
    retrieved: 2026-11-11T19:14:16Z
    snapshot_sha256: "edc665a0e5329bea296a9a9c9cc3129f572c1e1c5935602f556d08519855ce5b"
links: [provider/anthropic]
unknowns: [retires_on, pricing.effective_on]
schema: 1
provider: provider/anthropic
model_id: claude-fable-5-1
context_window: 1000000
max_output: 128000
input_modalities: [text, image]
output_modalities: [text]
released_on: 2026-09-01
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: null
    unit: per_million_tokens
    currency: USD
    input: "10"
    cached_input_read: "0.25"
    cached_input_write: "12.50"
    output: "50"
    batch_input: "5"
    batch_output: "25"
    effective_on: null
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-11-11"
provenance:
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
| 1-hour cache write | 20 USD per million tokens |
| Retirement | not sooner than 2027-09-01 |
| Batch output limit | not stated; the 300K batch beta on the models page lists no Fable or Mythos model |
| US-only inference | 1.1x every token price |

## model/anthropic/claude-fable-5-2

---
id: model/anthropic/claude-fable-5-2
type: model
title: Claude Fable 5.2
summary: "Claude Fable 5.2 (claude-fable-5-2): context 1,000,000 tokens, output up to 128,000, 8/40 USD per million input/output tokens, active."
aliases: [claude fable 5.2, fable 5.2, claude-fable-5-2]
status: current
observed_on: 2026-11-11
sources:
  - id: source/anthropic-pricing
    retrieved: 2026-11-11T19:14:05Z
    snapshot_sha256: "2b2bd28b8868e5b84e6f13b5e31d5e17a2fd36b091476f0c6c3495d32b725788"
  - id: source/anthropic-models
    retrieved: 2026-11-11T19:14:14Z
    snapshot_sha256: "01117ea1ab6e51eac2c9e18a728569eff81a91cc95a3c4ff01c79e7a8a9cd9bf"
  - id: source/anthropic-deprecations
    retrieved: 2026-11-11T19:14:16Z
    snapshot_sha256: "edc665a0e5329bea296a9a9c9cc3129f572c1e1c5935602f556d08519855ce5b"
links: [provider/anthropic]
unknowns: [retires_on, pricing.effective_on, pricing.cached_input_read, pricing.cached_input_write, pricing.batch_input, pricing.batch_output]
schema: 1
provider: provider/anthropic
model_id: claude-fable-5-2
context_window: 1000000
max_output: 128000
input_modalities: [text, image]
output_modalities: [text]
released_on: 2026-11-09
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: null
    unit: per_million_tokens
    currency: USD
    input: "8"
    cached_input_read: "0.20"
    cached_input_write: "10"
    output: "40"
    batch_input: "4"
    batch_output: "20"
    effective_on: null
  - surface: api
    tier: fast
    condition: Fast mode
    unit: per_million_tokens
    currency: USD
    input: "16"
    cached_input_read: null
    cached_input_write: null
    output: "80"
    batch_input: null
    batch_output: null
    effective_on: null
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-11-11"
provenance:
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
| 1-hour cache write | 16 USD per million tokens |
| Retirement | not sooner than 2027-11-09 |
| Batch output limit | not stated; the 300K batch beta on the models page lists no Fable or Mythos model |
| US-only inference | 1.1x every token price |

A null price field is a price the page does not list for that line.

## model/anthropic/claude-haiku-4-5

---
id: model/anthropic/claude-haiku-4-5
type: model
title: Claude Haiku 4.5
summary: "Claude Haiku 4.5 (claude-haiku-4-5-20251001): context 200,000 tokens, output up to 64,000, 1/5 USD per million input/output tokens, active."
aliases: [claude haiku 4.5, haiku 4.5, claude-haiku-4-5, claude-haiku-4-5-20251001]
status: current
observed_on: 2026-11-11
sources:
  - id: source/anthropic-pricing
    retrieved: 2026-11-11T19:14:05Z
    snapshot_sha256: "2b2bd28b8868e5b84e6f13b5e31d5e17a2fd36b091476f0c6c3495d32b725788"
  - id: source/anthropic-models
    retrieved: 2026-11-11T19:14:14Z
    snapshot_sha256: "01117ea1ab6e51eac2c9e18a728569eff81a91cc95a3c4ff01c79e7a8a9cd9bf"
  - id: source/anthropic-deprecations
    retrieved: 2026-11-11T19:14:16Z
    snapshot_sha256: "edc665a0e5329bea296a9a9c9cc3129f572c1e1c5935602f556d08519855ce5b"
links: [provider/anthropic]
unknowns: [retires_on, pricing.effective_on]
schema: 1
provider: provider/anthropic
model_id: claude-haiku-4-5-20251001
context_window: 200000
max_output: 64000
input_modalities: [text, image]
output_modalities: [text]
released_on: 2025-10-15
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: null
    unit: per_million_tokens
    currency: USD
    input: "1"
    cached_input_read: "0.10"
    cached_input_write: "1.25"
    output: "5"
    batch_input: "0.50"
    batch_output: "2.50"
    effective_on: null
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-11-11"
provenance:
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
| 1-hour cache write | 2 USD per million tokens |
| Retirement | not sooner than 2026-10-15 |

## model/anthropic/claude-haiku-5-5

---
id: model/anthropic/claude-haiku-5-5
type: model
title: Claude Haiku 5.5
summary: "Claude Haiku 5.5 (claude-haiku-5-5): context 1,000,000 tokens, output up to 128,000, 0.10/0.50 USD per million input/output tokens, active."
aliases: [claude haiku 5.5, haiku 5.5, claude-haiku-5-5]
status: current
observed_on: 2026-11-11
sources:
  - id: source/anthropic-pricing
    retrieved: 2026-11-11T19:14:05Z
    snapshot_sha256: "2b2bd28b8868e5b84e6f13b5e31d5e17a2fd36b091476f0c6c3495d32b725788"
  - id: source/anthropic-models
    retrieved: 2026-11-11T19:14:14Z
    snapshot_sha256: "01117ea1ab6e51eac2c9e18a728569eff81a91cc95a3c4ff01c79e7a8a9cd9bf"
  - id: source/anthropic-deprecations
    retrieved: 2026-11-11T19:14:16Z
    snapshot_sha256: "edc665a0e5329bea296a9a9c9cc3129f572c1e1c5935602f556d08519855ce5b"
links: [provider/anthropic]
unknowns: [retires_on, pricing.effective_on]
schema: 1
provider: provider/anthropic
model_id: claude-haiku-5-5
context_window: 1000000
max_output: 128000
input_modalities: [text, image]
output_modalities: [text]
released_on: 2026-10-07
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: "Prompt up to 100,000 tokens"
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
    condition: "Prompt over 100,000 tokens"
    unit: per_million_tokens
    currency: USD
    input: "0.50"
    cached_input_read: "0.05"
    cached_input_write: "0.625"
    output: "2.50"
    batch_input: "0.25"
    batch_output: "1.25"
    effective_on: null
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-11-11"
provenance:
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
| 1-hour cache write | 0.20 USD per million tokens (prompt up to 100,000 tokens), 1 (over) |
| Retirement | not sooner than 2027-10-07 |
| Batch output limit | 300K tokens with a beta header |
| US-only inference | 1.1x every token price |

## model/anthropic/claude-mythos-5

---
id: model/anthropic/claude-mythos-5
type: model
title: Claude Mythos 5
summary: "Claude Mythos 5 (claude-mythos-5): context 1,000,000 tokens, output up to 128,000, 10/50 USD per million input/output tokens, active."
aliases: [claude mythos 5, mythos 5, claude-mythos-5]
status: current
observed_on: 2026-11-11
sources:
  - id: source/anthropic-pricing
    retrieved: 2026-11-11T19:14:05Z
    snapshot_sha256: "2b2bd28b8868e5b84e6f13b5e31d5e17a2fd36b091476f0c6c3495d32b725788"
  - id: source/anthropic-models
    retrieved: 2026-11-11T19:14:14Z
    snapshot_sha256: "01117ea1ab6e51eac2c9e18a728569eff81a91cc95a3c4ff01c79e7a8a9cd9bf"
  - id: source/anthropic-deprecations
    retrieved: 2026-11-11T19:14:16Z
    snapshot_sha256: "edc665a0e5329bea296a9a9c9cc3129f572c1e1c5935602f556d08519855ce5b"
links: [provider/anthropic]
unknowns: [retires_on, pricing.effective_on]
schema: 1
provider: provider/anthropic
model_id: claude-mythos-5
context_window: 1000000
max_output: 128000
input_modalities: [text, image]
output_modalities: [text]
released_on: 2026-06-09
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: null
    unit: per_million_tokens
    currency: USD
    input: "10"
    cached_input_read: "1"
    cached_input_write: "12.50"
    output: "50"
    batch_input: "5"
    batch_output: "25"
    effective_on: null
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-11-11"
provenance:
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
| 1-hour cache write | 20 USD per million tokens |
| Retirement | not sooner than 2027-06-09 |
| Availability | organisations verified through an Anthropic verification program only |
| Batch output limit | not stated; the 300K batch beta on the models page lists no Fable or Mythos model |
| US-only inference | 1.1x every token price |

## model/anthropic/claude-mythos-5-1

---
id: model/anthropic/claude-mythos-5-1
type: model
title: Claude Mythos 5.1
summary: "Claude Mythos 5.1 (claude-mythos-5-1): context 1,000,000 tokens, output up to 128,000, 10/50 USD per million input/output tokens, active."
aliases: [claude mythos 5.1, mythos 5.1, claude-mythos-5-1]
status: current
observed_on: 2026-11-11
sources:
  - id: source/anthropic-pricing
    retrieved: 2026-11-11T19:14:05Z
    snapshot_sha256: "2b2bd28b8868e5b84e6f13b5e31d5e17a2fd36b091476f0c6c3495d32b725788"
  - id: source/anthropic-models
    retrieved: 2026-11-11T19:14:14Z
    snapshot_sha256: "01117ea1ab6e51eac2c9e18a728569eff81a91cc95a3c4ff01c79e7a8a9cd9bf"
  - id: source/anthropic-deprecations
    retrieved: 2026-11-11T19:14:16Z
    snapshot_sha256: "edc665a0e5329bea296a9a9c9cc3129f572c1e1c5935602f556d08519855ce5b"
links: [provider/anthropic]
unknowns: [retires_on, pricing.effective_on]
schema: 1
provider: provider/anthropic
model_id: claude-mythos-5-1
context_window: 1000000
max_output: 128000
input_modalities: [text, image]
output_modalities: [text]
released_on: 2026-09-01
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: null
    unit: per_million_tokens
    currency: USD
    input: "10"
    cached_input_read: "0.25"
    cached_input_write: "12.50"
    output: "50"
    batch_input: "5"
    batch_output: "25"
    effective_on: null
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-11-11"
provenance:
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
| 1-hour cache write | 20 USD per million tokens |
| Retirement | not sooner than 2027-09-01 |
| Availability | organisations verified through an Anthropic verification program only |
| Batch output limit | not stated; the 300K batch beta on the models page lists no Fable or Mythos model |
| US-only inference | 1.1x every token price |

## model/anthropic/claude-mythos-5-2

---
id: model/anthropic/claude-mythos-5-2
type: model
title: Claude Mythos 5.2
summary: "Claude Mythos 5.2 (claude-mythos-5-2): context 1,000,000 tokens, output up to 128,000, 8/40 USD per million input/output tokens, active."
aliases: [claude mythos 5.2, mythos 5.2, claude-mythos-5-2]
status: current
observed_on: 2026-11-11
sources:
  - id: source/anthropic-pricing
    retrieved: 2026-11-11T19:14:05Z
    snapshot_sha256: "2b2bd28b8868e5b84e6f13b5e31d5e17a2fd36b091476f0c6c3495d32b725788"
  - id: source/anthropic-models
    retrieved: 2026-11-11T19:14:14Z
    snapshot_sha256: "01117ea1ab6e51eac2c9e18a728569eff81a91cc95a3c4ff01c79e7a8a9cd9bf"
  - id: source/anthropic-deprecations
    retrieved: 2026-11-11T19:14:16Z
    snapshot_sha256: "edc665a0e5329bea296a9a9c9cc3129f572c1e1c5935602f556d08519855ce5b"
links: [provider/anthropic]
unknowns: [retires_on, pricing.effective_on, pricing.cached_input_read, pricing.cached_input_write, pricing.batch_input, pricing.batch_output]
schema: 1
provider: provider/anthropic
model_id: claude-mythos-5-2
context_window: 1000000
max_output: 128000
input_modalities: [text, image]
output_modalities: [text]
released_on: 2026-11-09
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: null
    unit: per_million_tokens
    currency: USD
    input: "8"
    cached_input_read: "0.20"
    cached_input_write: "10"
    output: "40"
    batch_input: "4"
    batch_output: "20"
    effective_on: null
  - surface: api
    tier: fast
    condition: Fast mode
    unit: per_million_tokens
    currency: USD
    input: "16"
    cached_input_read: null
    cached_input_write: null
    output: "80"
    batch_input: null
    batch_output: null
    effective_on: null
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-11-11"
provenance:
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
| 1-hour cache write | 16 USD per million tokens |
| Retirement | not sooner than 2027-11-09 |
| Availability | organisations verified through an Anthropic verification program only |
| Batch output limit | not stated; the 300K batch beta on the models page lists no Fable or Mythos model |
| US-only inference | 1.1x every token price |

A null price field is a price the page does not list for that line.

## model/anthropic/claude-opus-4

---
id: model/anthropic/claude-opus-4
type: model
title: Claude Opus 4
summary: "Claude Opus 4 (claude-opus-4-20250514): context 200,000 tokens, output up to 32,000, 15/75 USD per million input/output tokens, retired."
aliases: [claude opus 4, opus 4, claude-opus-4, claude-opus-4-20250514]
status: current
observed_on: 2026-11-11
sources:
  - id: source/anthropic-pricing
    retrieved: 2026-11-11T19:14:05Z
    snapshot_sha256: "2b2bd28b8868e5b84e6f13b5e31d5e17a2fd36b091476f0c6c3495d32b725788"
  - id: source/anthropic-models
    retrieved: 2026-11-11T19:14:14Z
    snapshot_sha256: "01117ea1ab6e51eac2c9e18a728569eff81a91cc95a3c4ff01c79e7a8a9cd9bf"
  - id: source/anthropic-deprecations
    retrieved: 2026-11-11T19:14:16Z
    snapshot_sha256: "edc665a0e5329bea296a9a9c9cc3129f572c1e1c5935602f556d08519855ce5b"
links: [provider/anthropic]
unknowns: [released_on, pricing.effective_on]
schema: 1
provider: provider/anthropic
model_id: claude-opus-4-20250514
context_window: 200000
max_output: 32000
input_modalities: [text, image]
output_modalities: [text]
released_on: null
retires_on: 2026-06-15
lifecycle: retired
pricing:
  - surface: api
    tier: standard
    condition: null
    unit: per_million_tokens
    currency: USD
    input: "15"
    cached_input_read: "1.50"
    cached_input_write: "18.75"
    output: "75"
    batch_input: "7.50"
    batch_output: "37.50"
    effective_on: null
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-11-11"
provenance:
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
| 1-hour cache write | 30 USD per million tokens |
| Deprecated on | 2026-04-14 |
| Availability | retired on the Claude API; the pricing page lists it as still offered on Google Cloud (Google managed) |

## model/anthropic/claude-opus-4-1

---
id: model/anthropic/claude-opus-4-1
type: model
title: Claude Opus 4.1
summary: "Claude Opus 4.1 (claude-opus-4-1-20250805): context 200,000 tokens, output up to 32,000, 15/75 USD per million input/output tokens, retired."
aliases: [claude opus 4.1, opus 4.1, claude-opus-4-1, claude-opus-4-1-20250805]
status: current
observed_on: 2026-11-11
sources:
  - id: source/anthropic-pricing
    retrieved: 2026-11-11T19:14:05Z
    snapshot_sha256: "2b2bd28b8868e5b84e6f13b5e31d5e17a2fd36b091476f0c6c3495d32b725788"
  - id: source/anthropic-models
    retrieved: 2026-11-11T19:14:14Z
    snapshot_sha256: "01117ea1ab6e51eac2c9e18a728569eff81a91cc95a3c4ff01c79e7a8a9cd9bf"
  - id: source/anthropic-deprecations
    retrieved: 2026-11-11T19:14:16Z
    snapshot_sha256: "edc665a0e5329bea296a9a9c9cc3129f572c1e1c5935602f556d08519855ce5b"
links: [provider/anthropic]
unknowns: [released_on, pricing.effective_on]
schema: 1
provider: provider/anthropic
model_id: claude-opus-4-1-20250805
context_window: 200000
max_output: 32000
input_modalities: [text, image]
output_modalities: [text]
released_on: null
retires_on: 2026-08-05
lifecycle: retired
pricing:
  - surface: api
    tier: standard
    condition: null
    unit: per_million_tokens
    currency: USD
    input: "15"
    cached_input_read: "1.50"
    cached_input_write: "18.75"
    output: "75"
    batch_input: "7.50"
    batch_output: "37.50"
    effective_on: null
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-11-11"
provenance:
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
| 1-hour cache write | 30 USD per million tokens |
| Deprecated on | 2026-06-05 |
| Availability | retired on the Claude API; the pricing page lists it as still offered on Google Cloud (Google managed) and Bedrock |

## model/anthropic/claude-opus-4-5

---
id: model/anthropic/claude-opus-4-5
type: model
title: Claude Opus 4.5
summary: "Claude Opus 4.5 (claude-opus-4-5-20251101): context 200,000 tokens, output up to 64,000, 5/25 USD per million input/output tokens, active."
aliases: [claude opus 4.5, opus 4.5, claude-opus-4-5, claude-opus-4-5-20251101]
status: current
observed_on: 2026-11-11
sources:
  - id: source/anthropic-pricing
    retrieved: 2026-11-11T19:14:05Z
    snapshot_sha256: "2b2bd28b8868e5b84e6f13b5e31d5e17a2fd36b091476f0c6c3495d32b725788"
  - id: source/anthropic-models
    retrieved: 2026-11-11T19:14:14Z
    snapshot_sha256: "01117ea1ab6e51eac2c9e18a728569eff81a91cc95a3c4ff01c79e7a8a9cd9bf"
  - id: source/anthropic-deprecations
    retrieved: 2026-11-11T19:14:16Z
    snapshot_sha256: "edc665a0e5329bea296a9a9c9cc3129f572c1e1c5935602f556d08519855ce5b"
links: [provider/anthropic]
unknowns: [retires_on, pricing.effective_on]
schema: 1
provider: provider/anthropic
model_id: claude-opus-4-5-20251101
context_window: 200000
max_output: 64000
input_modalities: [text, image]
output_modalities: [text]
released_on: 2025-11-24
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: null
    unit: per_million_tokens
    currency: USD
    input: "5"
    cached_input_read: "0.50"
    cached_input_write: "6.25"
    output: "25"
    batch_input: "2.50"
    batch_output: "12.50"
    effective_on: null
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-11-11"
provenance:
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
| 1-hour cache write | 10 USD per million tokens |
| Retirement | not sooner than 2026-11-24 |

## model/anthropic/claude-opus-4-6

---
id: model/anthropic/claude-opus-4-6
type: model
title: Claude Opus 4.6
summary: "Claude Opus 4.6 (claude-opus-4-6): context 1,000,000 tokens, output up to 128,000, 5/25 USD per million input/output tokens, active."
aliases: [claude opus 4.6, opus 4.6, claude-opus-4-6]
status: current
observed_on: 2026-11-11
sources:
  - id: source/anthropic-pricing
    retrieved: 2026-11-11T19:14:05Z
    snapshot_sha256: "2b2bd28b8868e5b84e6f13b5e31d5e17a2fd36b091476f0c6c3495d32b725788"
  - id: source/anthropic-models
    retrieved: 2026-11-11T19:14:14Z
    snapshot_sha256: "01117ea1ab6e51eac2c9e18a728569eff81a91cc95a3c4ff01c79e7a8a9cd9bf"
  - id: source/anthropic-deprecations
    retrieved: 2026-11-11T19:14:16Z
    snapshot_sha256: "edc665a0e5329bea296a9a9c9cc3129f572c1e1c5935602f556d08519855ce5b"
links: [provider/anthropic]
unknowns: [retires_on, pricing.effective_on]
schema: 1
provider: provider/anthropic
model_id: claude-opus-4-6
context_window: 1000000
max_output: 128000
input_modalities: [text, image]
output_modalities: [text]
released_on: 2026-02-05
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: null
    unit: per_million_tokens
    currency: USD
    input: "5"
    cached_input_read: "0.50"
    cached_input_write: "6.25"
    output: "25"
    batch_input: "2.50"
    batch_output: "12.50"
    effective_on: null
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-11-11"
provenance:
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
| 1-hour cache write | 10 USD per million tokens |
| Retirement | not sooner than 2027-02-05 |
| Batch output limit | 300K tokens with a beta header |
| US-only inference | 1.1x every token price |

## model/anthropic/claude-opus-4-7

---
id: model/anthropic/claude-opus-4-7
type: model
title: Claude Opus 4.7
summary: "Claude Opus 4.7 (claude-opus-4-7): context 1,000,000 tokens, output up to 128,000, 5/25 USD per million input/output tokens, active."
aliases: [claude opus 4.7, opus 4.7, claude-opus-4-7]
status: current
observed_on: 2026-11-11
sources:
  - id: source/anthropic-pricing
    retrieved: 2026-11-11T19:14:05Z
    snapshot_sha256: "2b2bd28b8868e5b84e6f13b5e31d5e17a2fd36b091476f0c6c3495d32b725788"
  - id: source/anthropic-models
    retrieved: 2026-11-11T19:14:14Z
    snapshot_sha256: "01117ea1ab6e51eac2c9e18a728569eff81a91cc95a3c4ff01c79e7a8a9cd9bf"
  - id: source/anthropic-deprecations
    retrieved: 2026-11-11T19:14:16Z
    snapshot_sha256: "edc665a0e5329bea296a9a9c9cc3129f572c1e1c5935602f556d08519855ce5b"
links: [provider/anthropic]
unknowns: [retires_on, pricing.effective_on]
schema: 1
provider: provider/anthropic
model_id: claude-opus-4-7
context_window: 1000000
max_output: 128000
input_modalities: [text, image]
output_modalities: [text]
released_on: 2026-04-16
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: null
    unit: per_million_tokens
    currency: USD
    input: "5"
    cached_input_read: "0.50"
    cached_input_write: "6.25"
    output: "25"
    batch_input: "2.50"
    batch_output: "12.50"
    effective_on: null
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-11-11"
provenance:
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
| 1-hour cache write | 10 USD per million tokens |
| Retirement | not sooner than 2027-04-16 |
| Batch output limit | 300K tokens with a beta header |
| US-only inference | 1.1x every token price |

## model/anthropic/claude-opus-4-8

---
id: model/anthropic/claude-opus-4-8
type: model
title: Claude Opus 4.8
summary: "Claude Opus 4.8 (claude-opus-4-8): context 1,000,000 tokens, output up to 128,000, 5/25 USD per million input/output tokens, active."
aliases: [claude opus 4.8, opus 4.8, claude-opus-4-8]
status: current
observed_on: 2026-11-11
sources:
  - id: source/anthropic-pricing
    retrieved: 2026-11-11T19:14:05Z
    snapshot_sha256: "2b2bd28b8868e5b84e6f13b5e31d5e17a2fd36b091476f0c6c3495d32b725788"
  - id: source/anthropic-models
    retrieved: 2026-11-11T19:14:14Z
    snapshot_sha256: "01117ea1ab6e51eac2c9e18a728569eff81a91cc95a3c4ff01c79e7a8a9cd9bf"
  - id: source/anthropic-deprecations
    retrieved: 2026-11-11T19:14:16Z
    snapshot_sha256: "edc665a0e5329bea296a9a9c9cc3129f572c1e1c5935602f556d08519855ce5b"
links: [provider/anthropic]
unknowns: [retires_on, pricing.effective_on, pricing.cached_input_read, pricing.cached_input_write, pricing.batch_input, pricing.batch_output]
schema: 1
provider: provider/anthropic
model_id: claude-opus-4-8
context_window: 1000000
max_output: 128000
input_modalities: [text, image]
output_modalities: [text]
released_on: 2026-05-28
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: null
    unit: per_million_tokens
    currency: USD
    input: "5"
    cached_input_read: "0.50"
    cached_input_write: "6.25"
    output: "25"
    batch_input: "2.50"
    batch_output: "12.50"
    effective_on: null
  - surface: api
    tier: fast
    condition: "Fast mode, deprecated for this model"
    unit: per_million_tokens
    currency: USD
    input: "10"
    cached_input_read: null
    cached_input_write: null
    output: "50"
    batch_input: null
    batch_output: null
    effective_on: null
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-11-11"
provenance:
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
| 1-hour cache write | 10 USD per million tokens |
| Retirement | not sooner than 2027-05-28 |
| Batch output limit | 300K tokens with a beta header |
| US-only inference | 1.1x every token price |

A null price field is a price the page does not list for that line.

## model/anthropic/claude-opus-5

---
id: model/anthropic/claude-opus-5
type: model
title: Claude Opus 5
summary: "Claude Opus 5 (claude-opus-5): context 1,000,000 tokens, output up to 128,000, 5/25 USD per million input/output tokens, active."
aliases: [claude opus 5, opus 5, claude-opus-5]
status: current
observed_on: 2026-11-11
sources:
  - id: source/anthropic-pricing
    retrieved: 2026-11-11T19:14:05Z
    snapshot_sha256: "2b2bd28b8868e5b84e6f13b5e31d5e17a2fd36b091476f0c6c3495d32b725788"
  - id: source/anthropic-models
    retrieved: 2026-11-11T19:14:14Z
    snapshot_sha256: "01117ea1ab6e51eac2c9e18a728569eff81a91cc95a3c4ff01c79e7a8a9cd9bf"
  - id: source/anthropic-deprecations
    retrieved: 2026-11-11T19:14:16Z
    snapshot_sha256: "edc665a0e5329bea296a9a9c9cc3129f572c1e1c5935602f556d08519855ce5b"
links: [provider/anthropic]
unknowns: [retires_on, pricing.effective_on, pricing.cached_input_read, pricing.cached_input_write, pricing.batch_input, pricing.batch_output]
schema: 1
provider: provider/anthropic
model_id: claude-opus-5
context_window: 1000000
max_output: 128000
input_modalities: [text, image]
output_modalities: [text]
released_on: 2026-07-24
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: null
    unit: per_million_tokens
    currency: USD
    input: "5"
    cached_input_read: "0.50"
    cached_input_write: "6.25"
    output: "25"
    batch_input: "2.50"
    batch_output: "12.50"
    effective_on: null
  - surface: api
    tier: fast
    condition: "Fast mode, in research preview for this model"
    unit: per_million_tokens
    currency: USD
    input: "10"
    cached_input_read: null
    cached_input_write: null
    output: "50"
    batch_input: null
    batch_output: null
    effective_on: null
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-11-11"
provenance:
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
| 1-hour cache write | 10 USD per million tokens |
| Retirement | not sooner than 2027-07-24 |
| Batch output limit | 300K tokens with a beta header |
| US-only inference | 1.1x every token price |

A null price field is a price the page does not list for that line.

## model/anthropic/claude-opus-5-5

---
id: model/anthropic/claude-opus-5-5
type: model
title: Claude Opus 5.5
summary: "Claude Opus 5.5 (claude-opus-5-5): context 1,000,000 tokens, output up to 128,000, 4/20 USD per million input/output tokens, active."
aliases: [claude opus 5.5, opus 5.5, claude-opus-5-5]
status: current
observed_on: 2026-11-11
sources:
  - id: source/anthropic-pricing
    retrieved: 2026-11-11T19:14:05Z
    snapshot_sha256: "2b2bd28b8868e5b84e6f13b5e31d5e17a2fd36b091476f0c6c3495d32b725788"
  - id: source/anthropic-models
    retrieved: 2026-11-11T19:14:14Z
    snapshot_sha256: "01117ea1ab6e51eac2c9e18a728569eff81a91cc95a3c4ff01c79e7a8a9cd9bf"
  - id: source/anthropic-deprecations
    retrieved: 2026-11-11T19:14:16Z
    snapshot_sha256: "edc665a0e5329bea296a9a9c9cc3129f572c1e1c5935602f556d08519855ce5b"
links: [provider/anthropic]
unknowns: [retires_on, pricing.effective_on, pricing.cached_input_read, pricing.cached_input_write, pricing.batch_input, pricing.batch_output]
schema: 1
provider: provider/anthropic
model_id: claude-opus-5-5
context_window: 1000000
max_output: 128000
input_modalities: [text, image]
output_modalities: [text]
released_on: 2026-09-22
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: null
    unit: per_million_tokens
    currency: USD
    input: "4"
    cached_input_read: "0.20"
    cached_input_write: "5"
    output: "20"
    batch_input: "2"
    batch_output: "10"
    effective_on: null
  - surface: api
    tier: fast
    condition: Fast mode
    unit: per_million_tokens
    currency: USD
    input: "8"
    cached_input_read: null
    cached_input_write: null
    output: "40"
    batch_input: null
    batch_output: null
    effective_on: null
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-11-11"
provenance:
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
| 1-hour cache write | 8 USD per million tokens |
| Retirement | not sooner than 2027-09-22 |
| Batch output limit | 300K tokens with a beta header |
| US-only inference | 1.1x every token price |

A null price field is a price the page does not list for that line.

## model/anthropic/claude-sonnet-4

---
id: model/anthropic/claude-sonnet-4
type: model
title: Claude Sonnet 4
summary: "Claude Sonnet 4 (claude-sonnet-4-20250514): context 200,000 tokens, output up to 64,000, 3/15 USD per million input/output tokens, retired."
aliases: [claude sonnet 4, sonnet 4, claude-sonnet-4, claude-sonnet-4-20250514]
status: current
observed_on: 2026-11-11
sources:
  - id: source/anthropic-pricing
    retrieved: 2026-11-11T19:14:05Z
    snapshot_sha256: "2b2bd28b8868e5b84e6f13b5e31d5e17a2fd36b091476f0c6c3495d32b725788"
  - id: source/anthropic-models
    retrieved: 2026-11-11T19:14:14Z
    snapshot_sha256: "01117ea1ab6e51eac2c9e18a728569eff81a91cc95a3c4ff01c79e7a8a9cd9bf"
  - id: source/anthropic-deprecations
    retrieved: 2026-11-11T19:14:16Z
    snapshot_sha256: "edc665a0e5329bea296a9a9c9cc3129f572c1e1c5935602f556d08519855ce5b"
links: [provider/anthropic]
unknowns: [released_on, pricing.effective_on]
schema: 1
provider: provider/anthropic
model_id: claude-sonnet-4-20250514
context_window: 200000
max_output: 64000
input_modalities: [text, image]
output_modalities: [text]
released_on: null
retires_on: 2026-06-15
lifecycle: retired
pricing:
  - surface: api
    tier: standard
    condition: null
    unit: per_million_tokens
    currency: USD
    input: "3"
    cached_input_read: "0.30"
    cached_input_write: "3.75"
    output: "15"
    batch_input: "1.50"
    batch_output: "7.50"
    effective_on: null
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-11-11"
provenance:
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
| 1-hour cache write | 6 USD per million tokens |
| Deprecated on | 2026-04-14 |
| Availability | retired on the Claude API; the pricing page lists it as still offered on Google Cloud (Google managed) and Bedrock |

## model/anthropic/claude-sonnet-4-5

---
id: model/anthropic/claude-sonnet-4-5
type: model
title: Claude Sonnet 4.5
summary: "Claude Sonnet 4.5 (claude-sonnet-4-5-20250929): context 200,000 tokens, output up to 64,000, 3/15 USD per million input/output tokens, deprecated."
aliases: [claude sonnet 4.5, sonnet 4.5, claude-sonnet-4-5, claude-sonnet-4-5-20250929]
status: current
observed_on: 2026-11-11
sources:
  - id: source/anthropic-pricing
    retrieved: 2026-11-11T19:14:05Z
    snapshot_sha256: "2b2bd28b8868e5b84e6f13b5e31d5e17a2fd36b091476f0c6c3495d32b725788"
  - id: source/anthropic-models
    retrieved: 2026-11-11T19:14:14Z
    snapshot_sha256: "01117ea1ab6e51eac2c9e18a728569eff81a91cc95a3c4ff01c79e7a8a9cd9bf"
  - id: source/anthropic-deprecations
    retrieved: 2026-11-11T19:14:16Z
    snapshot_sha256: "edc665a0e5329bea296a9a9c9cc3129f572c1e1c5935602f556d08519855ce5b"
links: [provider/anthropic]
unknowns: [pricing.effective_on]
schema: 1
provider: provider/anthropic
model_id: claude-sonnet-4-5-20250929
context_window: 200000
max_output: 64000
input_modalities: [text, image]
output_modalities: [text]
released_on: 2025-09-29
retires_on: 2026-11-30
lifecycle: deprecated
pricing:
  - surface: api
    tier: standard
    condition: null
    unit: per_million_tokens
    currency: USD
    input: "3"
    cached_input_read: "0.30"
    cached_input_write: "3.75"
    output: "15"
    batch_input: "1.50"
    batch_output: "7.50"
    effective_on: null
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-11-11"
provenance:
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
| 1-hour cache write | 6 USD per million tokens |
| Deprecated on | 2026-09-30 |

## model/anthropic/claude-sonnet-4-6

---
id: model/anthropic/claude-sonnet-4-6
type: model
title: Claude Sonnet 4.6
summary: "Claude Sonnet 4.6 (claude-sonnet-4-6): context 1,000,000 tokens, output up to 128,000, 3/15 USD per million input/output tokens, active."
aliases: [claude sonnet 4.6, sonnet 4.6, claude-sonnet-4-6]
status: current
observed_on: 2026-11-11
sources:
  - id: source/anthropic-pricing
    retrieved: 2026-11-11T19:14:05Z
    snapshot_sha256: "2b2bd28b8868e5b84e6f13b5e31d5e17a2fd36b091476f0c6c3495d32b725788"
  - id: source/anthropic-models
    retrieved: 2026-11-11T19:14:14Z
    snapshot_sha256: "01117ea1ab6e51eac2c9e18a728569eff81a91cc95a3c4ff01c79e7a8a9cd9bf"
  - id: source/anthropic-deprecations
    retrieved: 2026-11-11T19:14:16Z
    snapshot_sha256: "edc665a0e5329bea296a9a9c9cc3129f572c1e1c5935602f556d08519855ce5b"
links: [provider/anthropic]
unknowns: [retires_on, pricing.effective_on]
schema: 1
provider: provider/anthropic
model_id: claude-sonnet-4-6
context_window: 1000000
max_output: 128000
input_modalities: [text, image]
output_modalities: [text]
released_on: 2026-02-17
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: null
    unit: per_million_tokens
    currency: USD
    input: "3"
    cached_input_read: "0.30"
    cached_input_write: "3.75"
    output: "15"
    batch_input: "1.50"
    batch_output: "7.50"
    effective_on: null
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-11-11"
provenance:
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
| 1-hour cache write | 6 USD per million tokens |
| Retirement | not sooner than 2027-02-17 |
| Batch output limit | 300K tokens with a beta header |
| US-only inference | 1.1x every token price |

## model/anthropic/claude-sonnet-5

---
id: model/anthropic/claude-sonnet-5
type: model
title: Claude Sonnet 5
summary: "Claude Sonnet 5 (claude-sonnet-5): context 1,000,000 tokens, output up to 128,000, 2/10 USD per million input/output tokens, active."
aliases: [claude sonnet 5, sonnet 5, claude-sonnet-5]
status: current
observed_on: 2026-11-11
sources:
  - id: source/anthropic-pricing
    retrieved: 2026-11-11T19:14:05Z
    snapshot_sha256: "2b2bd28b8868e5b84e6f13b5e31d5e17a2fd36b091476f0c6c3495d32b725788"
  - id: source/anthropic-models
    retrieved: 2026-11-11T19:14:14Z
    snapshot_sha256: "01117ea1ab6e51eac2c9e18a728569eff81a91cc95a3c4ff01c79e7a8a9cd9bf"
  - id: source/anthropic-deprecations
    retrieved: 2026-11-11T19:14:16Z
    snapshot_sha256: "edc665a0e5329bea296a9a9c9cc3129f572c1e1c5935602f556d08519855ce5b"
links: [provider/anthropic]
unknowns: [retires_on, pricing.effective_on]
schema: 1
provider: provider/anthropic
model_id: claude-sonnet-5
context_window: 1000000
max_output: 128000
input_modalities: [text, image]
output_modalities: [text]
released_on: 2026-06-30
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: null
    unit: per_million_tokens
    currency: USD
    input: "2"
    cached_input_read: "0.20"
    cached_input_write: "2.50"
    output: "10"
    batch_input: "1"
    batch_output: "5"
    effective_on: null
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-11-11"
provenance:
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
| 1-hour cache write | 4 USD per million tokens |
| Retirement | not sooner than 2027-06-30 |
| Batch output limit | 300K tokens with a beta header |
| US-only inference | 1.1x every token price |
| Price note | the 2/10 USD introductory price became the standard price; the rise planned for 2026-09-01 did not happen |

## model/anthropic/claude-sonnet-5-5

---
id: model/anthropic/claude-sonnet-5-5
type: model
title: Claude Sonnet 5.5
summary: "Claude Sonnet 5.5 (claude-sonnet-5-5): context 1,000,000 tokens, output up to 128,000, 2/10 USD per million input/output tokens, active."
aliases: [claude sonnet 5.5, sonnet 5.5, claude-sonnet-5-5]
status: current
observed_on: 2026-11-11
sources:
  - id: source/anthropic-pricing
    retrieved: 2026-11-11T19:14:05Z
    snapshot_sha256: "2b2bd28b8868e5b84e6f13b5e31d5e17a2fd36b091476f0c6c3495d32b725788"
  - id: source/anthropic-models
    retrieved: 2026-11-11T19:14:14Z
    snapshot_sha256: "01117ea1ab6e51eac2c9e18a728569eff81a91cc95a3c4ff01c79e7a8a9cd9bf"
  - id: source/anthropic-deprecations
    retrieved: 2026-11-11T19:14:16Z
    snapshot_sha256: "edc665a0e5329bea296a9a9c9cc3129f572c1e1c5935602f556d08519855ce5b"
links: [provider/anthropic]
unknowns: [retires_on, pricing.effective_on]
schema: 1
provider: provider/anthropic
model_id: claude-sonnet-5-5
context_window: 1000000
max_output: 128000
input_modalities: [text, image]
output_modalities: [text]
released_on: 2026-09-28
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: null
    unit: per_million_tokens
    currency: USD
    input: "2"
    cached_input_read: "0.10"
    cached_input_write: "2.50"
    output: "10"
    batch_input: "1"
    batch_output: "5"
    effective_on: null
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-11-11"
provenance:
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
| 1-hour cache write | 4 USD per million tokens |
| Retirement | not sooner than 2027-09-28 |
| Batch output limit | 300K tokens with a beta header |
| US-only inference | 1.1x every token price |
