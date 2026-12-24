---
id: source/anthropic-fast-mode
type: source
title: Anthropic fast mode page
summary: "Fast mode guide: which Claude models have fast mode on which platform, its status per model and its prices."
aliases: [claude fast mode, anthropic fast mode]
status: current
observed_on: 2026-12-23
sources: []
links: []
unknowns: []
schema: 1
url: https://platform.claude.com/docs/en/build-with-claude/fast-mode
domains: [platform.claude.com]
feeds: [model]
fetch:
  method: plain
  machine_readable: https://platform.claude.com/docs/en/build-with-claude/fast-mode.md
extract: "The Availability section has one table per platform with the API, the status and the models. The Pricing section gives fast input and output prices per model and says that Google sets them where Google manages Claude on Google Cloud."
verify: "The prices are compared with the Fast mode table of the pricing page; the pricing page wins a disagreement."
cadence: daily
watch_for: "The price table does not name platforms: a model can have a price there and no fast mode on the Claude API, as Opus 5.6 on 2026-12-23. Where Google manages Claude on Google Cloud, Google sets the price and this page does not give it."
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-24"
provenance:
  - change: "2026-12-24"
    written:
      by: writing-agent
      model: "claude-opus-5-6"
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

Recipe, as run on 2026-12-23: a plain HTTPS GET of the Markdown version returns text/markdown; the platform is the heading above each availability table.

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://platform.claude.com/docs/en/build-with-claude/fast-mode.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.7.1 and its default user agent, curl/8.7.1, with no other header, following redirects.
