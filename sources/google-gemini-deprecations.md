---
id: source/google-gemini-deprecations
type: source
title: Gemini deprecations
summary: "Release and shutdown dates of Gemini API models, with recommended replacements and routing notices."
aliases: [gemini deprecations, gemini shutdown dates]
status: current
observed_on: 2026-11-11
sources: []
links: []
unknowns: []
schema: 1
url: https://aistudio.google.com/docs/deprecations
domains: [aistudio.google.com]
feeds: [model]
fetch:
  method: plain
  machine_readable: https://aistudio.google.com/docs/deprecations.md
extract: "Each family table gives the model code, the release date, the shutdown date (or No shutdown date announced) and the recommended replacement. A listed shutdown date makes the model deprecated with that date as retires_on; the page calls these dates the earliest possible ones. Callouts say when requests to a model are routed to another model."
verify: Compared with the callouts on the pricing and models pages and with the pinned Models.dev snapshot.
cadence: hourly
watch_for: "A model may be routed to another model instead of shut down; that is kept in the record body."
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

Recipe, as run on 2026-11-11: a plain HTTPS GET of the Markdown version and the row of each in-scope model code. Release dates come from this page.

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://aistudio.google.com/docs/deprecations.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.4.0 and its default user agent, curl/8.4.0, with no other header, following redirects.
