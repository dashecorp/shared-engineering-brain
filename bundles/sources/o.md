# Bundle: sources, first letter of the name o

Whole records of type source in id order, 10 records from source/openai-business-terms to source/openai-rate-limits. Each record follows a heading that names its id, as its file reads in this release; a relative link in a record is relative to that file.

## source/openai-business-terms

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

## source/openai-deprecations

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

## source/openai-help-account-sharing

---
id: source/openai-help-account-sharing
type: source
title: "OpenAI Account Sharing Policy (help article)"
summary: "OpenAI help article on account sharing: an account is for the individual who created it, and may be used on multiple devices."
aliases: [openai account sharing policy]
status: current
observed_on: 2026-12-11
sources: []
links: []
unknowns: [fetch.machine_readable]
schema: 1
url: https://help.openai.com/en/articles/10471989-openai-account-sharing-policy
domains: [help.openai.com]
feeds: [plan]
fetch:
  method: plain
  machine_readable: null
extract: "The section Who Can Use Your OpenAI Account gives who an account is for, and How Many Devices Can Use My Account gives the rule on devices."
verify: "The sharing rule is compared with sections 3.1 and 3.2 of the OpenAI Services Agreement."
cadence: weekly
watch_for: "The article answers on its numeric address with a redirect to this slug. A plain request returned it on 2026-12-11, so no browser was needed."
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

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://help.openai.com/en/articles/10471989-openai-account-sharing-policy`, one LF, then the text of the page's one `article` element as Python's html.parser reads it, character references decoded: script and style content left out; a line break at every start and end tag of p, div, li, h1 to h6, tr, td, th, br, ul, ol, table, section, pre and blockquote; in each line every run of whitespace cut to one space and both ends trimmed; empty lines dropped, and a line that starts with `Updated: ` and ends with ` ago` dropped, since it counts from the day of the request. That text is then written with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.4.0 and its default user agent, curl/8.4.0, with no other header, following redirects.

## source/openai-help-account-switching

---
id: source/openai-help-account-switching
type: source
title: "Using multiple ChatGPT accounts (help article)"
summary: "OpenAI help article on account switching in ChatGPT: up to 2 accounts signed in at a time, each with its own billing and subscriptions."
aliases: [chatgpt account switching]
status: current
observed_on: 2026-12-11
sources: []
links: []
unknowns: [fetch.machine_readable]
schema: 1
url: https://help.openai.com/en/articles/20001068-using-multiple-chatgpt-accounts-on-web-and-mobile
domains: [help.openai.com]
feeds: [plan]
fetch:
  method: plain
  machine_readable: null
extract: "The Overview and How the account switcher works give the number of accounts signed in at a time and what each account keeps; Availability says which workspace owners can allow or block switching."
verify: "No second public source describes the switcher; OpenAI is the only source."
cadence: weekly
watch_for: "Watched, not cited by a plan record yet. A plain request returned it on 2026-12-11, so no browser was needed."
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

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://help.openai.com/en/articles/20001068-using-multiple-chatgpt-accounts-on-web-and-mobile`, one LF, then the text of the page's one `article` element as Python's html.parser reads it, character references decoded: script and style content left out; a line break at every start and end tag of p, div, li, h1 to h6, tr, td, th, br, ul, ol, table, section, pre and blockquote; in each line every run of whitespace cut to one space and both ends trimmed; empty lines dropped, and a line that starts with `Updated: ` and ends with ` ago` dropped, since it counts from the day of the request. That text is then written with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.4.0 and its default user agent, curl/8.4.0, with no other header, following redirects.

## source/openai-help-codex-usage-pool

---
id: source/openai-help-codex-usage-pool
type: source
title: "Using Codex with your ChatGPT plan (help article)"
summary: "OpenAI help article on Codex in ChatGPT plans: availability of Codex Cloud, admin controls and the shared allowance and credit pool."
aliases: [codex chatgpt plan usage]
status: current
observed_on: 2026-12-11
sources: []
links: []
unknowns: [fetch.machine_readable]
schema: 1
url: https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan
domains: [help.openai.com]
feeds: [plan]
fetch:
  method: plain
  machine_readable: null
extract: "The section Why usage can run out names the products that use a shared allowance and credit pool; Availability names the plans with Codex Cloud; the Plugins section says who manages plugin installation in Business workspaces."
verify: "The shared pool is compared with the pricing page on learn.chatgpt.com, which names ChatGPT Work and Codex as sharing usage limits."
cadence: weekly
watch_for: "The article changes often; its Updated line was minutes old on 2026-12-11 and is left out of the snapshot. Products in the pool count only when available on a plan, and the pricing page lists ChatGPT for Excel sharing on Plus and Pro only."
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

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan`, one LF, then the text of the page's one `article` element as Python's html.parser reads it, character references decoded: script and style content left out; a line break at every start and end tag of p, div, li, h1 to h6, tr, td, th, br, ul, ol, table, section, pre and blockquote; in each line every run of whitespace cut to one space and both ends trimmed; empty lines dropped, and a line that starts with `Updated: ` and ends with ` ago` dropped, since it counts from the day of the request. That text is then written with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.4.0 and its default user agent, curl/8.4.0, with no other header, following redirects.

## source/openai-help-device-limits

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

## source/openai-help-legacy-codex-seats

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

## source/openai-models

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

## source/openai-pricing

---
id: source/openai-pricing
type: source
title: OpenAI API pricing page
summary: "OpenAI API list prices per model in USD: standard, batch, flex, fast and ultrafast tiers, short and long context, cache reads and writes."
aliases: [openai pricing, openai api pricing]
status: current
observed_on: 2026-11-11
sources: []
links: []
unknowns: []
schema: 1
url: https://developers.openai.com/api/docs/pricing
domains: [developers.openai.com]
feeds: [model, provider]
fetch:
  method: plain
  machine_readable: https://developers.openai.com/api/docs/pricing.md
extract: "The Flagship models section of the Markdown version has tables per service tier: Standard, Batch, Flex (under the Batch heading), Fast and Ultrafast. Newer models have short-context and long-context columns (input, output, cached input, 30m write, 12h write; short context is up to 272K input tokens), older models input, output and cached input. A dash is no price. Standard and Batch give the standard lines; Flex, Fast and Ultrafast give their own lines."
verify: Each price is compared with the Text tokens table and multiplier notes of the model page and with the pinned Models.dev snapshot. This page wins a disagreement.
cadence: hourly
watch_for: "The address platform.openai.com/docs/pricing redirects here. The marketing page openai.com/api/pricing answered 403 to curl with its default user agent; no browser-like user agent was tried, as the recipe does not imitate a browser, and this developer page is the price source. The 12-hour cache write, regional uplifts and promotional end dates have no field. Multimodal, specialised and fine-tuning tables are outside the first fill."
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-16"
provenance:
  - change: "2026-12-16"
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

Scope of the first fill: the models listed both in the Flagship models section here and in the catalog of the models page. On 2026-11-11 that is 15 models. The 12 other flagship-table models (gpt-4o, gpt-4o-mini, gpt-4.1, gpt-4.1-mini, gpt-5, gpt-5-mini, gpt-5-nano, gpt-5-pro, gpt-5.1, gpt-5.4-nano, o3 and o3-pro) are deprecated but still served; they are outside the first fill and come in a follow-up fact change, since the deprecations page that dates them is already watched.

Recipe, as run on 2026-11-11:

1. A plain HTTPS GET of the Markdown version returns text/markdown.
2. The Standard table gives input, cached_input_read, cached_input_write (the 30-minute write) and output for the short-context line, and the long-context columns for a second line conditioned on more than 272K input tokens.
3. The Batch table gives batch_input and batch_output of the same two lines.
4. The Flex, Fast and Ultrafast tables give one line per context range, without batch fields.
5. The 12-hour write is kept in the record body.

Run again on 2026-12-15 for model/openai/gpt-4o-mini-tts, with curl 8.7.1 and its default user agent: the Speech and transcription table, under the Multimodal models section, whose prices are per 1M tokens unless a row notes another unit. The Text row of a model gives input and its Audio row output. The Estimated cost column, a dash for that model, has no field.

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://developers.openai.com/api/docs/pricing.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.4.0 and its default user agent, curl/8.4.0, with no other header, following redirects.

## source/openai-rate-limits

---
id: source/openai-rate-limits
type: source
title: OpenAI rate limits guide
summary: "OpenAI usage tiers with qualification and monthly usage limits, and standard RPM and TPM per tier for model families."
aliases: [openai rate limits, openai usage tiers]
status: current
observed_on: 2026-11-11
sources: []
links: []
unknowns: []
schema: 1
url: https://developers.openai.com/api/docs/guides/rate-limits
domains: [developers.openai.com]
feeds: [model]
fetch:
  method: plain
  machine_readable: https://developers.openai.com/api/docs/guides/rate-limits.md
extract: "The Usage tiers table gives the qualification and monthly usage limit per tier (Free, Build, Launch, Grow). The Standard rate limits table, an HTML table inside the Markdown, gives RPM and TPM per tier for two model families (Astra, Sol and Terra; Luna)."
verify: Compared with the Rate limits tables of each model page.
cadence: daily
watch_for: "No record field holds rate limits; the values are kept with the collection snapshot."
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

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://developers.openai.com/api/docs/guides/rate-limits.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.4.0 and its default user agent, curl/8.4.0, with no other header, following redirects.
