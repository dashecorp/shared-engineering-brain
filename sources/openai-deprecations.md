---
id: source/openai-deprecations
type: source
title: OpenAI deprecations
summary: "Deprecated OpenAI models, snapshots and endpoints with shutdown dates and recommended replacements."
aliases: [openai deprecations, openai shutdowns]
status: current
observed_on: 2026-11-11
sources: []
links: []
unknowns: []
schema: 1
url: https://developers.openai.com/api/docs/deprecations
domains: [developers.openai.com]
feeds: [model]
fetch:
  method: plain
  machine_readable: https://developers.openai.com/api/docs/deprecations.md
extract: "Each dated section lists a shutdown date, the model ids (alias and snapshots) and the recommended replacement, under Upcoming deprecations or Past deprecations. A model in an upcoming section is deprecated with that shutdown date; a model listed nowhere on the page is active with no announced retirement."
verify: "Compared with the models catalog, which drops deprecated models, and with the pinned Models.dev snapshot."
cadence: hourly
watch_for: "Sections mix models, snapshots, endpoints and platform features. None of the 15 models of the first fill appears on the page on 2026-11-11."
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

Recipe, as run on 2026-11-11: a plain HTTPS GET of the Markdown version, then a search for each model id in scope. An id matches only as a whole code span between backticks, so gpt-5.4 does not match gpt-5.4-nano, and only in a table cell other than the replacement column or in a sentence saying that the model is deprecated.

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://developers.openai.com/api/docs/deprecations.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.4.0 and its default user agent, curl/8.4.0, with no other header, following redirects.
