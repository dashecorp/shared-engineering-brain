---
id: source/deepseek-chat-api
type: source
title: DeepSeek chat completion API reference
summary: "DeepSeek API reference for chat completions: the max_tokens range, which gives the maximum output as an exact token count."
aliases: [deepseek api reference, deepseek max tokens]
status: current
observed_on: 2026-11-11
sources: []
links: []
unknowns: []
schema: 1
url: https://api-docs.deepseek.com/api/create-chat-completion
domains: [api-docs.deepseek.com]
feeds: [model]
fetch:
  method: plain
  machine_readable: https://api-docs.deepseek.com/api/create-chat-completion.md
extract: "The max_tokens parameter section states the allowed range of output tokens, written as 384K with the exact count in parentheses (393216 on 2026-11-11), and the defaults per thinking mode. The exact count is the max_output of each model on the pricing page, which writes only 384K."
verify: "Compared with the MAX OUTPUT row of the pricing page, read with K as 1,024, and with the pinned Models.dev snapshot."
cadence: daily
watch_for: "The pricing page writes 1M and 384K without exact counts; this page gives the exact output limit only, so the context window stays null. The page is long API reference text; only the max_tokens section is read."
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

Recipe, as run on 2026-11-11: a plain HTTPS GET of the Markdown version and the max_tokens item of the request body parameters.

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://api-docs.deepseek.com/api/create-chat-completion.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.4.0 and its default user agent, curl/8.4.0, with no other header, following redirects.
