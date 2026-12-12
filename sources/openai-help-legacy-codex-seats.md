---
id: source/openai-help-legacy-codex-seats
type: source
title: "Managing legacy Codex seats in ChatGPT Business (help article)"
summary: "OpenAI help article on ChatGPT Business seat types: Standard, Premium and legacy Codex seats, the 2-seat minimum and spending limits."
aliases: [chatgpt business seat types, legacy codex seats]
status: current
observed_on: 2026-12-11
sources: []
links: []
unknowns: [fetch.machine_readable]
schema: 1
url: https://help.openai.com/en/articles/20001492-managing-legacy-codex-seats-in-chatgpt-business
domains: [help.openai.com]
feeds: [plan]
fetch:
  method: plain
  machine_readable: null
extract: "The Overview names the seat types; Availability gives the date from which Codex seats are closed to new workspaces; the section on moving to Standard or Premium gives the 2-seat minimum of a paid subscription; Manage credits and spending says who buys credits and who sets spending limits."
verify: "The seat minimum is compared with the 2+ users condition of the pricing page on learn.chatgpt.com."
cadence: weekly
watch_for: "The page covers all seat types, not only legacy Codex seats. It refers to a maximum number of paid seats without giving one. A plain request returned it on 2026-12-11."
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

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://help.openai.com/en/articles/20001492-managing-legacy-codex-seats-in-chatgpt-business`, one LF, then the text of the page's one `article` element as Python's html.parser reads it, character references decoded: script and style content left out; a line break at every start and end tag of p, div, li, h1 to h6, tr, td, th, br, ul, ol, table, section, pre and blockquote; in each line every run of whitespace cut to one space and both ends trimmed; empty lines dropped, and a line that starts with `Updated: ` and ends with ` ago` dropped, since it counts from the day of the request. That text is then written with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.4.0 and its default user agent, curl/8.4.0, with no other header, following redirects.
