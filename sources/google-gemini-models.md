---
id: source/google-gemini-models
type: source
title: Gemini models overview and model pages
summary: "Gemini models with model codes, context window, maximum output, input and output types, from the models overview and each model page."
aliases: [gemini models, gemini model codes]
status: current
observed_on: 2026-11-11
sources: []
links: []
unknowns: []
schema: 1
url: https://aistudio.google.com/docs/models
domains: [aistudio.google.com]
feeds: [model]
fetch:
  method: plain
  machine_readable: https://aistudio.google.com/docs/models.md
extract: "The overview lists the model codes by family. Each model page, such as /docs/models/gemini-4-carbon.md, gives the supported data types (inputs and output) and the token limits: a context window and a default and long-decode maximum output on Gemini 4 pages, an input token limit (read as the context window) and an output token limit on older pages. It also gives the versions and a Latest update month."
verify: Compared with the pinned Models.dev snapshot.
cadence: hourly
watch_for: "Latest update gives a month, not a date, so release dates come from the deprecations page. The overview shortens limits (65K); the model pages give exact numbers. The former address on ai.google.dev redirects here."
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

Recipe, as run on 2026-11-11: a plain HTTPS GET of the overview's Markdown version, then of each in-scope model page (11 pages). The Token limits cell holds the context window and the maximum output as integers with thousands separators.

Snapshot, byte for byte: one block per page, first the index page `https://aistudio.google.com/docs/models.md`, then the model pages `https://aistudio.google.com/docs/models/ID.md` for ID in gemini-4-carbon, gemini-4-argon, gemini-3.8-flash, gemini-3.6-flash, gemini-3.5-flash-lite, gemini-3.1-flash-lite, gemini-3.1-pro-preview, gemini-3-flash-preview, gemini-2.5-pro, gemini-2.5-flash and gemini-2.5-flash-lite (11 pages), in ascending code-point order of their URLs. Each block is the characters `==>`, one space, the page URL, one LF and the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The blocks are joined with one LF, so one blank line separates them. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.4.0 and its default user agent, curl/8.4.0, with no other header, following redirects.
