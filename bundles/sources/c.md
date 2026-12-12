# Bundle: sources, first letter of the name c

Whole records of type source in id order, 2 records from source/chatgpt-learn-auth to source/chatgpt-learn-pricing. Each record follows a heading that names its id, as its file reads in this release; a relative link in a record is relative to that file.

## source/chatgpt-learn-auth

---
id: source/chatgpt-learn-auth
type: source
title: "Codex authentication page"
summary: "Codex sign-in methods, where the login is stored, and the admin settings that force the login method and the ChatGPT workspace."
aliases: [codex auth, codex login]
status: current
observed_on: 2026-12-11
sources: []
links: []
unknowns: []
schema: 1
url: https://learn.chatgpt.com/docs/auth
domains: [learn.chatgpt.com]
feeds: [plan]
fetch:
  method: plain
  machine_readable: https://learn.chatgpt.com/docs/auth.md
extract: "The Markdown version gives the two sign-in methods (ChatGPT and API key), the credential store setting and its values, and the settings forced_login_method and forced_chatgpt_workspace_id."
verify: "No second public source; the Codex documentation is the only source of these settings."
cadence: weekly
watch_for: "Watched, not cited by a plan record yet: it is about the Codex tool, not the plan's terms."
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

Recipe, as run on 2026-12-11: a plain HTTPS GET of the Markdown version returns text/markdown.

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://learn.chatgpt.com/docs/auth.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.4.0 and its default user agent, curl/8.4.0, with no other header, following redirects.

## source/chatgpt-learn-pricing

---
id: source/chatgpt-learn-pricing
type: source
title: "ChatGPT and Codex pricing page"
summary: "ChatGPT plan prices for Work and Codex: the Business price per user, its billing condition, included usage and credits."
aliases: [chatgpt business pricing, codex pricing]
status: current
observed_on: 2026-12-11
sources: []
links: []
unknowns: []
schema: 1
url: https://learn.chatgpt.com/docs/pricing
domains: [learn.chatgpt.com]
feeds: [plan]
fetch:
  method: plain
  machine_readable: https://learn.chatgpt.com/docs/pricing.md
extract: "In the Markdown version, the Business PricingCard under the Business / Enterprise switcher gives the price, the interval per user per month and a footnote with the annual and monthly prices and the 2+ users condition, and a feature list that names credits and the admin controls. The footer of the included usage table says that local messages and cloud chats share the allowance."
verify: "The seat minimum is compared with the help article on legacy Codex seats. No second public page gives the price."
cadence: daily
watch_for: "The price is written with $ and no ISO 4217 code, so the currency is not read as USD. The Markdown was the same with Accept-Language de-DE, ja-JP and en-GB on 2026-12-11, from one network location; whether the price varies by region was not tested. The cards are MDX components, not tables."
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

Recipe, as run on 2026-12-11: a plain HTTPS GET of the Markdown version returns text/markdown.

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://learn.chatgpt.com/docs/pricing.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.4.0 and its default user agent, curl/8.4.0, with no other header, following redirects.
