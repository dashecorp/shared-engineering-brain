---
id: source/deepseek-updates
type: source
title: DeepSeek API change log
summary: "Dated DeepSeek API announcements: model releases, version updates, retirements of model names and price changes."
aliases: [deepseek change log, deepseek news]
status: current
observed_on: 2026-11-11
sources: []
links: []
unknowns: []
schema: 1
url: https://api-docs.deepseek.com/updates
domains: [api-docs.deepseek.com]
feeds: [model]
fetch:
  method: plain
  machine_readable: https://api-docs.deepseek.com/updates.md
extract: "The change log is a list of dated sections, newest first. A release, a version update, a retirement or a discontinuation of a model name is read from the section text, with the section date as its date."
verify: Compared with the model table and footnotes of the pricing page.
cadence: daily
watch_for: "DeepSeek has no deprecations page and states lifecycle in prose, so the sensor only detects a change and an agent reads each new section."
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

Recipe, as run on 2026-11-11: a plain HTTPS GET of the Markdown version, read from the newest section back to the first section that introduces each current model name.

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://api-docs.deepseek.com/updates.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.4.0 and its default user agent, curl/8.4.0, with no other header, following redirects.
