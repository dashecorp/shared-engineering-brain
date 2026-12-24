---
id: source/anthropic-batch-processing
type: source
title: Anthropic batch processing page
summary: "Message Batches API guide: batch limits, the beta header for up to 300,000 output tokens, and two Claude models on which that header does not work."
aliases: [claude message batches, anthropic batch api, extended output]
status: current
observed_on: 2026-12-23
sources: []
links: []
unknowns: []
schema: 1
url: https://platform.claude.com/docs/en/build-with-claude/batch-processing
domains: [platform.claude.com]
feeds: [model]
fetch:
  method: plain
  machine_readable: https://platform.claude.com/docs/en/build-with-claude/batch-processing.md
extract: "The section on extended output gives the beta header that raises a batch request from 128,000 to 300,000 output tokens, and names two models, Claude Opus 5.6 and Claude Sonnet 5.6, on which a request above 128,000 fails even with the header. The page does not list the models on which the header works; it points to another page for that."
verify: "The Max output note of the models overview lists the models with 300K batch output; the two models named here must be absent from it."
cadence: daily
watch_for: "Batch prices are taken from the pricing page, not from here. Only the two 5.6 records cite this page; the other Claude records take their batch limit from the models overview."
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

Recipe, as run on 2026-12-23: a plain HTTPS GET of the Markdown version returns text/markdown; the limit is in the prose under the extended output heading, not in a table.

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://platform.claude.com/docs/en/build-with-claude/batch-processing.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.7.1 and its default user agent, curl/8.7.1, with no other header, following redirects.
