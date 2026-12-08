---
id: source/google-gemini-rate-limits
type: source
title: Gemini API rate limits
summary: "Gemini API usage tiers, spend-based limits, batch enqueued tokens per model and the few per-model limits the page publishes."
aliases: [gemini rate limits, gemini usage tiers]
status: current
observed_on: 2026-11-11
sources: []
links: []
unknowns: []
schema: 1
url: https://aistudio.google.com/docs/rate-limits
domains: [aistudio.google.com]
feeds: [model]
fetch:
  method: plain
  machine_readable: https://aistudio.google.com/docs/rate-limits.md
extract: "The page gives the spend-based limit per usage tier, the tier qualifications and billing caps, per-model limits for a few models (Omni Flash, Decision) and batch enqueued tokens per model and tier. Interactive per-model limits of the text models are shown only in Google AI Studio after sign-in."
verify: "Compared within the page only; no second public source publishes these limits."
cadence: daily
watch_for: No record field holds rate limits. Per-model interactive limits of the text models are not public.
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

Recipe, as run on 2026-11-11: a plain HTTPS GET of the Markdown version.

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://aistudio.google.com/docs/rate-limits.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.4.0 and its default user agent, curl/8.4.0, with no other header, following redirects.
