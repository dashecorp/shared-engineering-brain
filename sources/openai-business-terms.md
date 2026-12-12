---
id: source/openai-business-terms
type: source
title: "OpenAI Services Agreement (business terms)"
summary: "The OpenAI Services Agreement, effective 2026-01-01, the terms of ChatGPT Business and Enterprise and the API: account, end user and usage limit rules."
aliases: [openai business terms, openai services agreement]
status: current
observed_on: 2026-12-11
sources: []
links: []
unknowns: [fetch.machine_readable]
schema: 1
url: https://openai.com/policies/services-agreement/
domains: [openai.com]
feeds: [plan]
fetch:
  method: plain
  machine_readable: null
extract: "Section 3.1 (Customer Account) gives the rule on sharing access and login credentials, section 3.2 (End Users) that an End User Account is provisioned to and used by a single End User, and section 3.3 (h) and (i) the restrictions on rate limits and Usage Limits. The Effective line under the title gives the date."
verify: "OpenAI is the only source of its own terms; the PDF the page links on cdn.openai.com is a copy of the same text, not a second source."
cadence: weekly
watch_for: "The address openai.com/policies/business-terms answers 308 and redirects here; the page links the previous business terms. A plain request returned the page on 2026-12-11, so no browser was needed. A new Effective date is a new version of the terms."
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

Recipe, as run on 2026-12-11: a plain HTTPS GET of the page returns server-rendered HTML, and the sections are read from the text of its `article` element.

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://openai.com/policies/services-agreement/`, one LF, then the text of the page's one `article` element as Python's html.parser reads it, character references decoded: script and style content left out; a line break at every start and end tag of p, div, li, h1 to h6, tr, td, th, br, ul, ol, table, section, pre and blockquote; in each line every run of whitespace cut to one space and both ends trimmed; empty lines dropped, and a line that starts with `Updated: ` and ends with ` ago` dropped, since it counts from the day of the request. That text is then written with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.4.0 and its default user agent, curl/8.4.0, with no other header, following redirects.
