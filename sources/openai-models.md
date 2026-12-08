---
id: source/openai-models
type: source
title: OpenAI models catalog and model pages
summary: "OpenAI models in the current catalog with context window, maximum output, modalities and per-tier rate limits from each model page."
aliases: [openai models, openai model catalog]
status: current
observed_on: 2026-11-11
sources: []
links: []
unknowns: []
schema: 1
url: https://developers.openai.com/api/docs/models
domains: [developers.openai.com]
feeds: [model]
fetch:
  method: plain
  machine_readable: https://developers.openai.com/api/docs/models.md
extract: "The catalog list of the Markdown version names the current models, each linked to a page such as /api/docs/models/gpt-6-astra.md. Each model page gives under Model details the input and output modalities, the context window, the maximum input tokens, the maximum output tokens and the knowledge cutoff, and under Rate limits one table per tier with RPM, TPM and batch queue limit."
verify: "Limits and modalities are compared with the pinned Models.dev snapshot, and per-model rate limits with the family table of the rate limits guide."
cadence: hourly
watch_for: "Model pages give no release date, so released_on stays null. The maximum input tokens differ from the context window and have no field. Rate limits have no field and are kept with the collection snapshot."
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

Recipe, as run on 2026-11-11: a plain HTTPS GET of the catalog's Markdown version, then of the page of each model in scope (15 pages). The numbers in Model details are written with thousands separators and are read as integers.

Snapshot, byte for byte: one block per page, first the index page `https://developers.openai.com/api/docs/models.md`, then the model pages `https://developers.openai.com/api/docs/models/ID.md` for ID in gpt-6-astra, gpt-6.1-sol, gpt-6.1-terra, gpt-6-luna, gpt-6-sol, gpt-5.6-sol, gpt-5.6-terra, gpt-5.6-luna, gpt-5.5, gpt-5.5-pro, gpt-5.4, gpt-5.4-pro, gpt-5.4-mini, gpt-5.2 and gpt-5.2-pro (15 pages), in ascending code-point order of their URLs. Each block is the characters `==>`, one space, the page URL, one LF and the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The blocks are joined with one LF, so one blank line separates them. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.4.0 and its default user agent, curl/8.4.0, with no other header, following redirects.
