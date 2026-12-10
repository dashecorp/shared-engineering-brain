# Bundle: models, provider google

Whole records of type model in id order, 11 records from model/google/gemini-2.5-flash to model/google/gemini-4-carbon. Each record follows a heading that names its id, as its file reads in this release; a relative link in a record is relative to that file.

## model/google/gemini-2.5-flash

---
id: model/google/gemini-2.5-flash
type: model
title: Gemini 2.5 Flash
summary: "Gemini 2.5 Flash (gemini-2.5-flash): context 1,048,576 tokens, output up to 65,536, 0/0 USD per million input/output tokens, deprecated."
aliases: [gemini 2.5 flash, gemini-2.5-flash]
status: current
observed_on: 2026-11-11
sources:
  - id: source/google-gemini-pricing
    retrieved: 2026-11-11T19:14:25Z
    snapshot_sha256: "89f037b1c010dd52bd32dac24f16f58a47bdb8f3a201b3c5a238827bb1bebca5"
    path: "../../../sources/google-gemini-pricing.md"
    read_on: 2026-11-11
  - id: source/google-gemini-models
    retrieved: 2026-11-11T19:14:29Z
    snapshot_sha256: "03802294a5cdc4c8626c2795f1344a9b2305435e3a67d4ed9d6e924cd71d9cf8"
    path: "../../../sources/google-gemini-models.md"
    read_on: 2026-11-11
  - id: source/google-gemini-deprecations
    retrieved: 2026-11-11T19:14:30Z
    snapshot_sha256: "d7e00a8daea3696e054a911e8997d826416a467c1b667189992d63e2ad933c0c"
    path: "../../../sources/google-gemini-deprecations.md"
    read_on: 2026-11-11
links: [provider/google]
unknowns: [pricing.cached_input_read, pricing.cached_input_write, pricing.batch_input, pricing.batch_output, pricing.effective_on]
schema: 1
provider: provider/google
model_id: gemini-2.5-flash
context_window: 1048576
max_output: 65536
input_modalities: [text, image, video, audio]
output_modalities: [text]
released_on: 2025-06-17
retires_on: 2026-12-01
lifecycle: deprecated
pricing:
  - surface: api
    tier: free
    condition: Free tier
    unit: per_million_tokens
    currency: USD
    input: "0"
    cached_input_read: null
    cached_input_write: null
    output: "0"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: standard
    condition: "Text, image or video input"
    unit: per_million_tokens
    currency: USD
    input: "0.30"
    cached_input_read: "0.03"
    cached_input_write: null
    output: "2.50"
    batch_input: "0.15"
    batch_output: "1.25"
    effective_on: null
  - surface: api
    tier: flex
    condition: "Text, image or video input"
    unit: per_million_tokens
    currency: USD
    input: "0.15"
    cached_input_read: "0.03"
    cached_input_write: null
    output: "1.25"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: priority
    condition: "Text, image or video input"
    unit: per_million_tokens
    currency: USD
    input: "0.54"
    cached_input_read: "0.054"
    cached_input_write: null
    output: "4.50"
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
| Audio input | 1.00 standard, 0.50 batch and flex, 1.80 priority; cached 0.1, 0.1, 0.18 |
| Cache storage | 1.00 USD per million tokens per hour; 1.80 priority |
| Shutdown | from 2026-12-01 requests route to gemini-3.5-flash-lite at its prices |

A null price field is a price the page does not list for that line.

## model/google/gemini-2.5-flash-lite

---
id: model/google/gemini-2.5-flash-lite
type: model
title: Gemini 2.5 Flash-Lite
summary: "Gemini 2.5 Flash-Lite (gemini-2.5-flash-lite): context 1,048,576 tokens, output up to 65,536, 0/0 USD per million input/output tokens, active."
aliases: [gemini 2.5 flash-lite, gemini-2.5-flash-lite]
status: current
observed_on: 2026-11-11
sources:
  - id: source/google-gemini-pricing
    retrieved: 2026-11-11T19:14:25Z
    snapshot_sha256: "89f037b1c010dd52bd32dac24f16f58a47bdb8f3a201b3c5a238827bb1bebca5"
    path: "../../../sources/google-gemini-pricing.md"
    read_on: 2026-11-11
  - id: source/google-gemini-models
    retrieved: 2026-11-11T19:14:29Z
    snapshot_sha256: "03802294a5cdc4c8626c2795f1344a9b2305435e3a67d4ed9d6e924cd71d9cf8"
    path: "../../../sources/google-gemini-models.md"
    read_on: 2026-11-11
  - id: source/google-gemini-deprecations
    retrieved: 2026-11-11T19:14:30Z
    snapshot_sha256: "d7e00a8daea3696e054a911e8997d826416a467c1b667189992d63e2ad933c0c"
    path: "../../../sources/google-gemini-deprecations.md"
    read_on: 2026-11-11
links: [provider/google]
unknowns: [retires_on, pricing.cached_input_read, pricing.cached_input_write, pricing.batch_input, pricing.batch_output, pricing.effective_on]
schema: 1
provider: provider/google
model_id: gemini-2.5-flash-lite
context_window: 1048576
max_output: 65536
input_modalities: [text, image, audio, video, pdf]
output_modalities: [text]
released_on: 2025-07-22
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: free
    condition: Free tier
    unit: per_million_tokens
    currency: USD
    input: "0"
    cached_input_read: null
    cached_input_write: null
    output: "0"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: standard
    condition: "Text, image or video input"
    unit: per_million_tokens
    currency: USD
    input: "0.10"
    cached_input_read: "0.01"
    cached_input_write: null
    output: "0.40"
    batch_input: "0.05"
    batch_output: "0.20"
    effective_on: null
  - surface: api
    tier: flex
    condition: "Text, image or video input"
    unit: per_million_tokens
    currency: USD
    input: "0.05"
    cached_input_read: "0.01"
    cached_input_write: null
    output: "0.20"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: priority
    condition: "Text, image or video input"
    unit: per_million_tokens
    currency: USD
    input: "0.18"
    cached_input_read: "0.018"
    cached_input_write: null
    output: "0.72"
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
| Audio input | 0.30 standard, 0.15 batch and flex, 0.54 priority; cached 0.03, 0.03, 0.054 |
| Cache storage | 1.00 USD per million tokens per hour; 1.80 priority |
| Shutdown | none announced; access limited to earlier users |

A null price field is a price the page does not list for that line.

## model/google/gemini-2.5-pro

---
id: model/google/gemini-2.5-pro
type: model
title: Gemini 2.5 Pro
summary: "Gemini 2.5 Pro (gemini-2.5-pro): context 1,048,576 tokens, output up to 65,536, 0/0 USD per million input/output tokens, deprecated."
aliases: [gemini 2.5 pro, gemini-2.5-pro]
status: current
observed_on: 2026-11-11
sources:
  - id: source/google-gemini-pricing
    retrieved: 2026-11-11T19:14:25Z
    snapshot_sha256: "89f037b1c010dd52bd32dac24f16f58a47bdb8f3a201b3c5a238827bb1bebca5"
    path: "../../../sources/google-gemini-pricing.md"
    read_on: 2026-11-11
  - id: source/google-gemini-models
    retrieved: 2026-11-11T19:14:29Z
    snapshot_sha256: "03802294a5cdc4c8626c2795f1344a9b2305435e3a67d4ed9d6e924cd71d9cf8"
    path: "../../../sources/google-gemini-models.md"
    read_on: 2026-11-11
  - id: source/google-gemini-deprecations
    retrieved: 2026-11-11T19:14:30Z
    snapshot_sha256: "d7e00a8daea3696e054a911e8997d826416a467c1b667189992d63e2ad933c0c"
    path: "../../../sources/google-gemini-deprecations.md"
    read_on: 2026-11-11
links: [provider/google]
unknowns: [pricing.cached_input_read, pricing.cached_input_write, pricing.batch_input, pricing.batch_output, pricing.effective_on]
schema: 1
provider: provider/google
model_id: gemini-2.5-pro
context_window: 1048576
max_output: 65536
input_modalities: [text, image, audio, video, pdf]
output_modalities: [text]
released_on: 2025-06-17
retires_on: 2026-12-01
lifecycle: deprecated
pricing:
  - surface: api
    tier: free
    condition: Free tier
    unit: per_million_tokens
    currency: USD
    input: "0"
    cached_input_read: null
    cached_input_write: null
    output: "0"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: standard
    condition: Prompt up to 200K tokens
    unit: per_million_tokens
    currency: USD
    input: "1.25"
    cached_input_read: "0.125"
    cached_input_write: null
    output: "10.00"
    batch_input: "0.625"
    batch_output: "5.00"
    effective_on: null
  - surface: api
    tier: long-context
    condition: Prompt over 200K tokens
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
    tier: flex
    condition: Prompt up to 200K tokens
    unit: per_million_tokens
    currency: USD
    input: "0.625"
    cached_input_read: "0.125"
    cached_input_write: null
    output: "5.00"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: flex
    condition: Prompt over 200K tokens
    unit: per_million_tokens
    currency: USD
    input: "1.25"
    cached_input_read: "0.25"
    cached_input_write: null
    output: "7.50"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: priority
    condition: Prompt up to 200K tokens
    unit: per_million_tokens
    currency: USD
    input: "2.25"
    cached_input_read: "0.225"
    cached_input_write: null
    output: "18.00"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: priority
    condition: Prompt over 200K tokens
    unit: per_million_tokens
    currency: USD
    input: "4.50"
    cached_input_read: "0.45"
    cached_input_write: null
    output: "27.00"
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
| Cache storage | 4.50 USD per million tokens per hour; 8.10 priority |
| Shutdown | from 2026-12-01 requests route to gemini-3.8-flash at its prices |

A null price field is a price the page does not list for that line.

## model/google/gemini-3-flash-preview

---
id: model/google/gemini-3-flash-preview
type: model
title: Gemini 3 Flash Preview
summary: "Gemini 3 Flash Preview (gemini-3-flash-preview): context 1,048,576 tokens, output up to 65,536, 0/0 USD per million input/output tokens, active."
aliases: [gemini 3 flash preview, gemini-3-flash-preview]
status: current
observed_on: 2026-11-11
sources:
  - id: source/google-gemini-pricing
    retrieved: 2026-11-11T19:14:25Z
    snapshot_sha256: "89f037b1c010dd52bd32dac24f16f58a47bdb8f3a201b3c5a238827bb1bebca5"
    path: "../../../sources/google-gemini-pricing.md"
    read_on: 2026-11-11
  - id: source/google-gemini-models
    retrieved: 2026-11-11T19:14:29Z
    snapshot_sha256: "03802294a5cdc4c8626c2795f1344a9b2305435e3a67d4ed9d6e924cd71d9cf8"
    path: "../../../sources/google-gemini-models.md"
    read_on: 2026-11-11
  - id: source/google-gemini-deprecations
    retrieved: 2026-11-11T19:14:30Z
    snapshot_sha256: "d7e00a8daea3696e054a911e8997d826416a467c1b667189992d63e2ad933c0c"
    path: "../../../sources/google-gemini-deprecations.md"
    read_on: 2026-11-11
links: [provider/google]
unknowns: [retires_on, pricing.cached_input_write, pricing.batch_input, pricing.batch_output, pricing.effective_on]
schema: 1
provider: provider/google
model_id: gemini-3-flash-preview
context_window: 1048576
max_output: 65536
input_modalities: [text, image, audio, video, pdf]
output_modalities: [text]
released_on: 2025-12-17
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: free
    condition: Free tier
    unit: per_million_tokens
    currency: USD
    input: "0"
    cached_input_read: "0"
    cached_input_write: null
    output: "0"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: standard
    condition: "Text, image or video input"
    unit: per_million_tokens
    currency: USD
    input: "0.50"
    cached_input_read: "0.05"
    cached_input_write: null
    output: "3.00"
    batch_input: "0.25"
    batch_output: "1.50"
    effective_on: null
  - surface: api
    tier: flex
    condition: "Text, image or video input"
    unit: per_million_tokens
    currency: USD
    input: "0.25"
    cached_input_read: "0.05"
    cached_input_write: null
    output: "1.50"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: priority
    condition: "Text, image or video input"
    unit: per_million_tokens
    currency: USD
    input: "0.90"
    cached_input_read: "0.09"
    cached_input_write: null
    output: "5.40"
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
| Audio input | 1.00 standard, 0.50 batch and flex, 1.80 priority; cached 0.10, 0.10, 0.18 |
| Cache storage | 1.00 USD per million tokens per hour; 1.80 priority |
| Shutdown | none announced; recommended replacement gemini-3.6-flash |

A null price field is a price the page does not list for that line.

## model/google/gemini-3.1-flash-lite

---
id: model/google/gemini-3.1-flash-lite
type: model
title: Gemini 3.1 Flash-Lite
summary: "Gemini 3.1 Flash-Lite (gemini-3.1-flash-lite): context 1,048,576 tokens, output up to 65,536, 0/0 USD per million input/output tokens, deprecated."
aliases: [gemini 3.1 flash-lite, gemini-3.1-flash-lite]
status: current
observed_on: 2026-11-11
sources:
  - id: source/google-gemini-pricing
    retrieved: 2026-11-11T19:14:25Z
    snapshot_sha256: "89f037b1c010dd52bd32dac24f16f58a47bdb8f3a201b3c5a238827bb1bebca5"
    path: "../../../sources/google-gemini-pricing.md"
    read_on: 2026-11-11
  - id: source/google-gemini-models
    retrieved: 2026-11-11T19:14:29Z
    snapshot_sha256: "03802294a5cdc4c8626c2795f1344a9b2305435e3a67d4ed9d6e924cd71d9cf8"
    path: "../../../sources/google-gemini-models.md"
    read_on: 2026-11-11
  - id: source/google-gemini-deprecations
    retrieved: 2026-11-11T19:14:30Z
    snapshot_sha256: "d7e00a8daea3696e054a911e8997d826416a467c1b667189992d63e2ad933c0c"
    path: "../../../sources/google-gemini-deprecations.md"
    read_on: 2026-11-11
links: [provider/google]
unknowns: [pricing.cached_input_read, pricing.cached_input_write, pricing.batch_input, pricing.batch_output, pricing.effective_on]
schema: 1
provider: provider/google
model_id: gemini-3.1-flash-lite
context_window: 1048576
max_output: 65536
input_modalities: [text, image, audio, video, pdf]
output_modalities: [text]
released_on: 2026-05-07
retires_on: 2027-05-07
lifecycle: deprecated
pricing:
  - surface: api
    tier: free
    condition: Free tier
    unit: per_million_tokens
    currency: USD
    input: "0"
    cached_input_read: null
    cached_input_write: null
    output: "0"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: standard
    condition: "Text, image or video input"
    unit: per_million_tokens
    currency: USD
    input: "0.25"
    cached_input_read: "0.025"
    cached_input_write: null
    output: "1.50"
    batch_input: "0.125"
    batch_output: "0.75"
    effective_on: null
  - surface: api
    tier: flex
    condition: "Text, image or video input"
    unit: per_million_tokens
    currency: USD
    input: "0.125"
    cached_input_read: "0.0125"
    cached_input_write: null
    output: "0.75"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: priority
    condition: "Text, image or video input"
    unit: per_million_tokens
    currency: USD
    input: "0.45"
    cached_input_read: "0.045"
    cached_input_write: null
    output: "2.70"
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
| Audio input | 0.50 standard, 0.25 batch and flex, 0.90 priority; cached 0.05, 0.025, 0.09 |
| Cache storage | 1.00 USD per million tokens per hour; 0.50 batch and flex; 1.80 priority |
| Shutdown | earliest possible date 2027-05-07; replacement gemini-3.5-flash-lite |

A null price field is a price the page does not list for that line.

## model/google/gemini-3.1-pro-preview

---
id: model/google/gemini-3.1-pro-preview
type: model
title: Gemini 3.1 Pro Preview
summary: "Gemini 3.1 Pro Preview (gemini-3.1-pro-preview): context 1,048,576 tokens, output up to 65,536, 2.00/12.00 USD per million input/output tokens, active."
aliases: [gemini 3.1 pro preview, gemini-3.1-pro-preview]
status: current
observed_on: 2026-11-11
sources:
  - id: source/google-gemini-pricing
    retrieved: 2026-11-11T19:14:25Z
    snapshot_sha256: "89f037b1c010dd52bd32dac24f16f58a47bdb8f3a201b3c5a238827bb1bebca5"
    path: "../../../sources/google-gemini-pricing.md"
    read_on: 2026-11-11
  - id: source/google-gemini-models
    retrieved: 2026-11-11T19:14:29Z
    snapshot_sha256: "03802294a5cdc4c8626c2795f1344a9b2305435e3a67d4ed9d6e924cd71d9cf8"
    path: "../../../sources/google-gemini-models.md"
    read_on: 2026-11-11
  - id: source/google-gemini-deprecations
    retrieved: 2026-11-11T19:14:30Z
    snapshot_sha256: "d7e00a8daea3696e054a911e8997d826416a467c1b667189992d63e2ad933c0c"
    path: "../../../sources/google-gemini-deprecations.md"
    read_on: 2026-11-11
links: [provider/google]
unknowns: [retires_on, pricing.cached_input_write, pricing.effective_on, pricing.batch_input, pricing.batch_output]
schema: 1
provider: provider/google
model_id: gemini-3.1-pro-preview
context_window: 1048576
max_output: 65536
input_modalities: [text, image, audio, video, pdf]
output_modalities: [text]
released_on: 2026-02-19
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: Prompt up to 200K tokens
    unit: per_million_tokens
    currency: USD
    input: "2.00"
    cached_input_read: "0.20"
    cached_input_write: null
    output: "12.00"
    batch_input: "1.00"
    batch_output: "6.00"
    effective_on: null
  - surface: api
    tier: long-context
    condition: Prompt over 200K tokens
    unit: per_million_tokens
    currency: USD
    input: "4.00"
    cached_input_read: "0.40"
    cached_input_write: null
    output: "18.00"
    batch_input: "2.00"
    batch_output: "9.00"
    effective_on: null
  - surface: api
    tier: flex
    condition: Prompt up to 200K tokens
    unit: per_million_tokens
    currency: USD
    input: "1.00"
    cached_input_read: "0.20"
    cached_input_write: null
    output: "6.00"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: flex
    condition: Prompt over 200K tokens
    unit: per_million_tokens
    currency: USD
    input: "2.00"
    cached_input_read: "0.40"
    cached_input_write: null
    output: "9.00"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: priority
    condition: Prompt up to 200K tokens
    unit: per_million_tokens
    currency: USD
    input: "3.60"
    cached_input_read: "0.36"
    cached_input_write: null
    output: "21.60"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: priority
    condition: Prompt over 200K tokens
    unit: per_million_tokens
    currency: USD
    input: "7.20"
    cached_input_read: "0.72"
    cached_input_write: null
    output: "32.40"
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
| Free tier | not available |
| Cache storage | 4.50 USD per million tokens per hour; 8.10 priority |
| Contributor tier | invite-only private preview at 1.00 input, 0.10 cached input, 6.00 output up to 200K |

A null price field is a price the page does not list for that line.

## model/google/gemini-3.5-flash-lite

---
id: model/google/gemini-3.5-flash-lite
type: model
title: Gemini 3.5 Flash-Lite
summary: "Gemini 3.5 Flash-Lite (gemini-3.5-flash-lite): context 1,048,576 tokens, output up to 65,536, 0/0 USD per million input/output tokens, active."
aliases: [gemini 3.5 flash-lite, gemini-3.5-flash-lite]
status: current
observed_on: 2026-11-11
sources:
  - id: source/google-gemini-pricing
    retrieved: 2026-11-11T19:14:25Z
    snapshot_sha256: "89f037b1c010dd52bd32dac24f16f58a47bdb8f3a201b3c5a238827bb1bebca5"
    path: "../../../sources/google-gemini-pricing.md"
    read_on: 2026-11-11
  - id: source/google-gemini-models
    retrieved: 2026-11-11T19:14:29Z
    snapshot_sha256: "03802294a5cdc4c8626c2795f1344a9b2305435e3a67d4ed9d6e924cd71d9cf8"
    path: "../../../sources/google-gemini-models.md"
    read_on: 2026-11-11
  - id: source/google-gemini-deprecations
    retrieved: 2026-11-11T19:14:30Z
    snapshot_sha256: "d7e00a8daea3696e054a911e8997d826416a467c1b667189992d63e2ad933c0c"
    path: "../../../sources/google-gemini-deprecations.md"
    read_on: 2026-11-11
links: [provider/google]
unknowns: [retires_on, pricing.cached_input_read, pricing.cached_input_write, pricing.batch_input, pricing.batch_output, pricing.effective_on]
schema: 1
provider: provider/google
model_id: gemini-3.5-flash-lite
context_window: 1048576
max_output: 65536
input_modalities: [text, image, audio, video, pdf]
output_modalities: [text]
released_on: 2026-07-21
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: free
    condition: Free tier
    unit: per_million_tokens
    currency: USD
    input: "0"
    cached_input_read: null
    cached_input_write: null
    output: "0"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: standard
    condition: null
    unit: per_million_tokens
    currency: USD
    input: "0.30"
    cached_input_read: "0.03"
    cached_input_write: null
    output: "2.50"
    batch_input: "0.15"
    batch_output: "1.25"
    effective_on: null
  - surface: api
    tier: flex
    condition: null
    unit: per_million_tokens
    currency: USD
    input: "0.15"
    cached_input_read: "0.02"
    cached_input_write: null
    output: "1.25"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: priority
    condition: null
    unit: per_million_tokens
    currency: USD
    input: "0.54"
    cached_input_read: "0.05"
    cached_input_write: null
    output: "4.50"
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
| Input price | the same for text, image, video and audio |
| Cache storage | 1.00 USD per million tokens per hour |
| Contributor tier | invite-only private preview at 0.15 input, 0.015 cached input, 1.25 output |

A null price field is a price the page does not list for that line.

## model/google/gemini-3.6-flash

---
id: model/google/gemini-3.6-flash
type: model
title: Gemini 3.6 Flash
summary: "Gemini 3.6 Flash (gemini-3.6-flash): context 1,048,576 tokens, output up to 65,536, 0/0 USD per million input/output tokens, active."
aliases: [gemini 3.6 flash, gemini-3.6-flash]
status: current
observed_on: 2026-11-11
sources:
  - id: source/google-gemini-pricing
    retrieved: 2026-11-11T19:14:25Z
    snapshot_sha256: "89f037b1c010dd52bd32dac24f16f58a47bdb8f3a201b3c5a238827bb1bebca5"
    path: "../../../sources/google-gemini-pricing.md"
    read_on: 2026-11-11
  - id: source/google-gemini-models
    retrieved: 2026-11-11T19:14:29Z
    snapshot_sha256: "03802294a5cdc4c8626c2795f1344a9b2305435e3a67d4ed9d6e924cd71d9cf8"
    path: "../../../sources/google-gemini-models.md"
    read_on: 2026-11-11
  - id: source/google-gemini-deprecations
    retrieved: 2026-11-11T19:14:30Z
    snapshot_sha256: "d7e00a8daea3696e054a911e8997d826416a467c1b667189992d63e2ad933c0c"
    path: "../../../sources/google-gemini-deprecations.md"
    read_on: 2026-11-11
links: [provider/google]
unknowns: [retires_on, pricing.cached_input_write, pricing.batch_input, pricing.batch_output, pricing.effective_on]
schema: 1
provider: provider/google
model_id: gemini-3.6-flash
context_window: 1048576
max_output: 65536
input_modalities: [text, image, audio, video, pdf]
output_modalities: [text]
released_on: 2026-07-21
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: free
    condition: Free tier
    unit: per_million_tokens
    currency: USD
    input: "0"
    cached_input_read: "0"
    cached_input_write: null
    output: "0"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: standard
    condition: Until 2026-12-31
    unit: per_million_tokens
    currency: USD
    input: "0.75"
    cached_input_read: "0.075"
    cached_input_write: null
    output: "3.75"
    batch_input: "0.375"
    batch_output: "1.875"
    effective_on: null
  - surface: api
    tier: standard
    condition: From 2027-01-01
    unit: per_million_tokens
    currency: USD
    input: "1.50"
    cached_input_read: "0.15"
    cached_input_write: null
    output: "7.50"
    batch_input: "0.75"
    batch_output: "3.75"
    effective_on: 2027-01-01
  - surface: api
    tier: flex
    condition: Until 2026-12-31
    unit: per_million_tokens
    currency: USD
    input: "0.375"
    cached_input_read: "0.0375"
    cached_input_write: null
    output: "1.875"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: flex
    condition: From 2027-01-01
    unit: per_million_tokens
    currency: USD
    input: "0.75"
    cached_input_read: "0.075"
    cached_input_write: null
    output: "3.75"
    batch_input: null
    batch_output: null
    effective_on: 2027-01-01
  - surface: api
    tier: priority
    condition: Until 2026-12-31
    unit: per_million_tokens
    currency: USD
    input: "1.35"
    cached_input_read: "0.135"
    cached_input_write: null
    output: "6.75"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: priority
    condition: From 2027-01-01
    unit: per_million_tokens
    currency: USD
    input: "2.70"
    cached_input_read: "0.27"
    cached_input_write: null
    output: "13.50"
    batch_input: null
    batch_output: null
    effective_on: 2027-01-01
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
| Cache storage | 0.50 USD per million tokens per hour until 2026-12-31, 1.00 from 2027-01-01 |

A null price field is a price the page does not list for that line.

## model/google/gemini-3.8-flash

---
id: model/google/gemini-3.8-flash
type: model
title: Gemini 3.8 Flash
summary: "Gemini 3.8 Flash (gemini-3.8-flash): context 1,048,576 tokens, output up to 65,536, 0/0 USD per million input/output tokens, active."
aliases: [gemini 3.8 flash, gemini-3.8-flash]
status: current
observed_on: 2026-11-11
sources:
  - id: source/google-gemini-pricing
    retrieved: 2026-11-11T19:14:25Z
    snapshot_sha256: "89f037b1c010dd52bd32dac24f16f58a47bdb8f3a201b3c5a238827bb1bebca5"
    path: "../../../sources/google-gemini-pricing.md"
    read_on: 2026-11-11
  - id: source/google-gemini-models
    retrieved: 2026-11-11T19:14:29Z
    snapshot_sha256: "03802294a5cdc4c8626c2795f1344a9b2305435e3a67d4ed9d6e924cd71d9cf8"
    path: "../../../sources/google-gemini-models.md"
    read_on: 2026-11-11
  - id: source/google-gemini-deprecations
    retrieved: 2026-11-11T19:14:30Z
    snapshot_sha256: "d7e00a8daea3696e054a911e8997d826416a467c1b667189992d63e2ad933c0c"
    path: "../../../sources/google-gemini-deprecations.md"
    read_on: 2026-11-11
links: [provider/google]
unknowns: [retires_on, pricing.cached_input_write, pricing.batch_input, pricing.batch_output, pricing.effective_on]
schema: 1
provider: provider/google
model_id: gemini-3.8-flash
context_window: 1048576
max_output: 65536
input_modalities: [text, image, audio, video, pdf]
output_modalities: [text]
released_on: 2026-09-02
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: free
    condition: Free tier
    unit: per_million_tokens
    currency: USD
    input: "0"
    cached_input_read: "0"
    cached_input_write: null
    output: "0"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: standard
    condition: Until 2026-12-31
    unit: per_million_tokens
    currency: USD
    input: "0.75"
    cached_input_read: "0.075"
    cached_input_write: null
    output: "3.75"
    batch_input: "0.375"
    batch_output: "1.875"
    effective_on: null
  - surface: api
    tier: standard
    condition: From 2027-01-01
    unit: per_million_tokens
    currency: USD
    input: "1.50"
    cached_input_read: "0.15"
    cached_input_write: null
    output: "7.50"
    batch_input: "0.75"
    batch_output: "3.75"
    effective_on: 2027-01-01
  - surface: api
    tier: flex
    condition: Until 2026-12-31
    unit: per_million_tokens
    currency: USD
    input: "0.375"
    cached_input_read: "0.0375"
    cached_input_write: null
    output: "1.875"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: flex
    condition: From 2027-01-01
    unit: per_million_tokens
    currency: USD
    input: "0.75"
    cached_input_read: "0.075"
    cached_input_write: null
    output: "3.75"
    batch_input: null
    batch_output: null
    effective_on: 2027-01-01
  - surface: api
    tier: priority
    condition: Until 2026-12-31
    unit: per_million_tokens
    currency: USD
    input: "1.35"
    cached_input_read: "0.135"
    cached_input_write: null
    output: "6.75"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: priority
    condition: From 2027-01-01
    unit: per_million_tokens
    currency: USD
    input: "2.70"
    cached_input_read: "0.27"
    cached_input_write: null
    output: "13.50"
    batch_input: null
    batch_output: null
    effective_on: 2027-01-01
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
| Cache storage | 0.50 USD per million tokens per hour until 2026-12-31, 1.00 from 2027-01-01 |
| Contributor tier | invite-only private preview at 0.375 input, 0.0375 cached input, 1.875 output |

A null price field is a price the page does not list for that line.

## model/google/gemini-4-argon

---
id: model/google/gemini-4-argon
type: model
title: Gemini 4 Argon
summary: "Gemini 4 Argon (gemini-4-argon): context 1,048,576 tokens, output up to 65,536, 2.00/10.00 USD per million input/output tokens, active."
aliases: [gemini 4 argon, gemini-4-argon]
status: current
observed_on: 2026-11-11
sources:
  - id: source/google-gemini-pricing
    retrieved: 2026-11-11T19:14:25Z
    snapshot_sha256: "89f037b1c010dd52bd32dac24f16f58a47bdb8f3a201b3c5a238827bb1bebca5"
    path: "../../../sources/google-gemini-pricing.md"
    read_on: 2026-11-11
  - id: source/google-gemini-models
    retrieved: 2026-11-11T19:14:29Z
    snapshot_sha256: "03802294a5cdc4c8626c2795f1344a9b2305435e3a67d4ed9d6e924cd71d9cf8"
    path: "../../../sources/google-gemini-models.md"
    read_on: 2026-11-11
  - id: source/google-gemini-deprecations
    retrieved: 2026-11-11T19:14:30Z
    snapshot_sha256: "d7e00a8daea3696e054a911e8997d826416a467c1b667189992d63e2ad933c0c"
    path: "../../../sources/google-gemini-deprecations.md"
    read_on: 2026-11-11
links: [provider/google]
unknowns: [retires_on, pricing.cached_input_write, pricing.effective_on, pricing.batch_input, pricing.batch_output]
schema: 1
provider: provider/google
model_id: gemini-4-argon
context_window: 1048576
max_output: 65536
input_modalities: [text, image, audio, video, pdf]
output_modalities: [text]
released_on: 2026-10-13
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: Until 2026-11-30
    unit: per_million_tokens
    currency: USD
    input: "2.00"
    cached_input_read: "0.10"
    cached_input_write: null
    output: "10.00"
    batch_input: "1.00"
    batch_output: "5.00"
    effective_on: null
  - surface: api
    tier: standard
    condition: From 2026-12-01
    unit: per_million_tokens
    currency: USD
    input: "4.00"
    cached_input_read: "0.20"
    cached_input_write: null
    output: "20.00"
    batch_input: "2.00"
    batch_output: "10.00"
    effective_on: 2026-12-01
  - surface: api
    tier: flex
    condition: Until 2026-11-30
    unit: per_million_tokens
    currency: USD
    input: "1.00"
    cached_input_read: "0.05"
    cached_input_write: null
    output: "5.00"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: flex
    condition: From 2026-12-01
    unit: per_million_tokens
    currency: USD
    input: "2.00"
    cached_input_read: "0.10"
    cached_input_write: null
    output: "10.00"
    batch_input: null
    batch_output: null
    effective_on: 2026-12-01
  - surface: api
    tier: priority
    condition: Until 2026-11-30
    unit: per_million_tokens
    currency: USD
    input: "3.60"
    cached_input_read: "0.18"
    cached_input_write: null
    output: "18.00"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: priority
    condition: From 2026-12-01
    unit: per_million_tokens
    currency: USD
    input: "7.20"
    cached_input_read: "0.36"
    cached_input_write: null
    output: "36.00"
    batch_input: null
    batch_output: null
    effective_on: 2026-12-01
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
| Free tier | not available |
| Context caching | implicit only |
| Long decode | output up to 1,048,576 tokens |
| Contributor tier | invite-only private preview at 1.00 input, 0.05 cached input, 5.00 output |

A null price field is a price the page does not list for that line.

## model/google/gemini-4-carbon

---
id: model/google/gemini-4-carbon
type: model
title: Gemini 4 Carbon
summary: "Gemini 4 Carbon (gemini-4-carbon): context 1,048,576 tokens, output up to 65,536, 2.00/10.00 USD per million input/output tokens, active."
aliases: [gemini 4 carbon, gemini-4-carbon]
status: current
observed_on: 2026-11-11
sources:
  - id: source/google-gemini-pricing
    retrieved: 2026-11-11T19:14:25Z
    snapshot_sha256: "89f037b1c010dd52bd32dac24f16f58a47bdb8f3a201b3c5a238827bb1bebca5"
    path: "../../../sources/google-gemini-pricing.md"
    read_on: 2026-11-11
  - id: source/google-gemini-models
    retrieved: 2026-11-11T19:14:29Z
    snapshot_sha256: "03802294a5cdc4c8626c2795f1344a9b2305435e3a67d4ed9d6e924cd71d9cf8"
    path: "../../../sources/google-gemini-models.md"
    read_on: 2026-11-11
  - id: source/google-gemini-deprecations
    retrieved: 2026-11-11T19:14:30Z
    snapshot_sha256: "d7e00a8daea3696e054a911e8997d826416a467c1b667189992d63e2ad933c0c"
    path: "../../../sources/google-gemini-deprecations.md"
    read_on: 2026-11-11
links: [provider/google]
unknowns: [retires_on, pricing.cached_input_write, pricing.effective_on, pricing.batch_input, pricing.batch_output]
schema: 1
provider: provider/google
model_id: gemini-4-carbon
context_window: 1048576
max_output: 65536
input_modalities: [text, image, audio, video, pdf]
output_modalities: [text]
released_on: 2026-11-10
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: Until 2026-11-30
    unit: per_million_tokens
    currency: USD
    input: "2.00"
    cached_input_read: "0.10"
    cached_input_write: null
    output: "10.00"
    batch_input: "1.00"
    batch_output: "5.00"
    effective_on: null
  - surface: api
    tier: standard
    condition: From 2026-12-01
    unit: per_million_tokens
    currency: USD
    input: "4.00"
    cached_input_read: "0.20"
    cached_input_write: null
    output: "20.00"
    batch_input: "2.00"
    batch_output: "10.00"
    effective_on: 2026-12-01
  - surface: api
    tier: flex
    condition: Until 2026-11-30
    unit: per_million_tokens
    currency: USD
    input: "1.00"
    cached_input_read: "0.05"
    cached_input_write: null
    output: "5.00"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: flex
    condition: From 2026-12-01
    unit: per_million_tokens
    currency: USD
    input: "2.00"
    cached_input_read: "0.10"
    cached_input_write: null
    output: "10.00"
    batch_input: null
    batch_output: null
    effective_on: 2026-12-01
  - surface: api
    tier: priority
    condition: Until 2026-11-30
    unit: per_million_tokens
    currency: USD
    input: "3.60"
    cached_input_read: "0.18"
    cached_input_write: null
    output: "18.00"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: priority
    condition: From 2026-12-01
    unit: per_million_tokens
    currency: USD
    input: "7.20"
    cached_input_read: "0.36"
    cached_input_write: null
    output: "36.00"
    batch_input: null
    batch_output: null
    effective_on: 2026-12-01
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
| Free tier | not available |
| Context caching | implicit only |
| Long decode | output up to 1,048,576 tokens |

A null price field is a price the page does not list for that line.
