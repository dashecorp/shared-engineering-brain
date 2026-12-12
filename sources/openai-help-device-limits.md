---
id: source/openai-help-device-limits
type: source
title: "Card and device limits in ChatGPT (help article)"
summary: "OpenAI help article on the card and device limits of paid ChatGPT plans, and the plans that do not count toward them."
aliases: [chatgpt device limit]
status: current
observed_on: 2026-12-11
sources: []
links: []
unknowns: [fetch.machine_readable]
schema: 1
url: https://help.openai.com/en/articles/20001559-understanding-card-and-device-limits-in-chatgpt
domains: [help.openai.com]
feeds: [plan]
fetch:
  method: plain
  machine_readable: null
extract: "The Overview names the plans that device limits apply to and the workspace plans that do not count toward the limit."
verify: "No second public source states the device limit; OpenAI is the only source."
cadence: weekly
watch_for: "The article gives no number for the device limit. A plain request returned it on 2026-12-11, so no browser was needed."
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

Recipe, as run on 2026-12-11: a plain HTTPS GET of the article returns server-rendered HTML.

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://help.openai.com/en/articles/20001559-understanding-card-and-device-limits-in-chatgpt`, one LF, then the text of the page's one `article` element as Python's html.parser reads it, character references decoded: script and style content left out; a line break at every start and end tag of p, div, li, h1 to h6, tr, td, th, br, ul, ol, table, section, pre and blockquote; in each line every run of whitespace cut to one space and both ends trimmed; empty lines dropped, and a line that starts with `Updated: ` and ends with ` ago` dropped, since it counts from the day of the request. That text is then written with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.4.0 and its default user agent, curl/8.4.0, with no other header, following redirects.
