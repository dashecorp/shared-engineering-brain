# Bundle: plans

Whole records of type plan in id order, 1 record from plan/openai/chatgpt-business to plan/openai/chatgpt-business. Each record follows a heading that names its id, as its file reads in this release; a relative link in a record is relative to that file.

## plan/openai/chatgpt-business

---
id: plan/openai/chatgpt-business
type: plan
title: ChatGPT Business
summary: "ChatGPT Business: 20 per user per month billed annually for 2 or more users, 25 billed monthly; Standard and Premium seats include Codex."
aliases: [chatgpt business]
status: current
observed_on: 2026-12-11
sources:
  - id: source/openai-business-terms
    retrieved: 2026-12-11T23:19:43Z
    snapshot_sha256: "05d9f091db17a3a723fdfcab573c115e03bfd56aaff7682eb55c299488bbd45d"
    path: "../../../sources/openai-business-terms.md"
    read_on: 2026-12-11
  - id: source/chatgpt-learn-pricing
    retrieved: 2026-12-11T23:19:45Z
    snapshot_sha256: "9a35c68802d89a0f8bc8ceffacf988547a3c9bce5ee052be124d6c48d81b35c6"
    path: "../../../sources/chatgpt-learn-pricing.md"
    read_on: 2026-12-11
  - id: source/openai-help-account-sharing
    retrieved: 2026-12-11T23:19:46Z
    snapshot_sha256: "6cf7a0b0e7c445667606e07e71df9cca8d741e9d224f24fee5496bc69a21fef2"
    path: "../../../sources/openai-help-account-sharing.md"
    read_on: 2026-12-11
  - id: source/openai-help-device-limits
    retrieved: 2026-12-11T23:19:47Z
    snapshot_sha256: "f740c2a31fdbfb966e1def222b3b431acb500082acf3dc722af25b9f2951a9d5"
    path: "../../../sources/openai-help-device-limits.md"
    read_on: 2026-12-11
  - id: source/openai-help-codex-usage-pool
    retrieved: 2026-12-11T23:19:50Z
    snapshot_sha256: "3ac3bcc85473286db706ad3bf17ac029b01fce5934ce5d4bba8732dc61f77864"
    path: "../../../sources/openai-help-codex-usage-pool.md"
    read_on: 2026-12-11
  - id: source/openai-help-legacy-codex-seats
    retrieved: 2026-12-11T23:19:51Z
    snapshot_sha256: "4909ad67cfa5a9a4a75c8a8c9e106435832a71295d628c506e843cd8b0d0a9e4"
    path: "../../../sources/openai-help-legacy-codex-seats.md"
    read_on: 2026-12-11
links: [provider/openai]
unknowns: [prices.currency, seats.max, concurrent_sessions]
schema: 1
provider: provider/openai
name: ChatGPT Business
audience: business
prices:
  - amount: "20"
    currency: null
    per: user-month
    billed: annually
    condition: "2 or more users"
  - amount: "25"
    currency: null
    per: user-month
    billed: monthly
    condition: null
seats:
  min: 2
  max: null
  types: [Standard, Premium]
sign_in: "\"End User Accounts may only be provisioned to, registered for, and used by, a single End User\" (Services Agreement 3.2)."
sharing: "\"Customer will not share Account access credentials or individual login credentials between multiple users\" (3.1); an account is for the individual who created it."
devices: An account may be used on multiple devices; Business workspace plans do not count toward the device limit of paid personal plans.
concurrent_sessions: null
usage_limits:
  model: A usage allowance comes with the plan, shared by local messages and cloud chats; estimates per five-hour period for Plus and Standard Business are not fixed message limits; weekly limits may apply.
  pooled_with: [Codex, ChatGPT Work]
  extra: ChatGPT credits, shared across the workspace, extend usage beyond the included limits.
included_tools:
  - name: Codex
    condition: null
  - name: Codex Cloud
    condition: Subject to rollout and workspace settings.
admin_controls: [SAML SSO and MFA, Spending limits set by workspace owners and admins, Plugin installation managed by admins and owners]
terms_url: https://openai.com/policies/services-agreement/
lifecycle: available
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-12"
provenance:
  - change: "2026-12-12"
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

Prices show $ and no ISO code. Since 2026-06-24 Codex seats without a seat fee are closed to new Business workspaces or to existing workspaces that had never added a Codex seat. For plans that use shared allowances or credits, the Codex article also pools ChatGPT for Excel and Workspace Agents when available; the pricing page lists Excel on Plus and Pro only.
