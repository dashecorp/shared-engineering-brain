# Bundle: sources, first letter of the name c

Whole records of type source in id order, 13 records from source/chatgpt-learn-auth to source/codex-skills. Each record follows a heading that names its id, as its file reads in this release; a relative link in a record is relative to that file.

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

## source/claude-code-changelog

---
id: source/claude-code-changelog
type: source
title: "Claude Code changelog"
summary: "Release notes of Claude Code by version, newest first."
aliases: [claude code changelog, claude code releases]
status: current
observed_on: 2026-12-18
sources: []
links: []
unknowns: []
schema: 1
url: https://code.claude.com/docs/en/changelog
domains: [code.claude.com]
feeds: [harness]
fetch:
  method: plain
  machine_readable: https://code.claude.com/docs/en/changelog.md
extract: "The first bold version number after the introduction is the latest release, with its date on the next line."
verify: "The page says it is generated from the CHANGELOG.md of the anthropics/claude-code repository on GitHub."
cadence: daily
watch_for: "A large page, about 1.7 MB of Markdown; the whole page is hashed."
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-18"
provenance:
  - change: "2026-12-18"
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

Recipe, as run on 2026-12-18: a plain HTTPS GET of the Markdown version returns text/markdown.

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://code.claude.com/docs/en/changelog.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.7.1 and its default user agent, curl/8.7.1, with no other header, following redirects.

## source/claude-code-context-window

---
id: source/claude-code-context-window
type: source
title: "Claude Code context window page"
summary: "What Claude Code loads into the context window and which instructions, memory and skills reload after a compact."
aliases: [claude code compaction, claude code context window]
status: current
observed_on: 2026-12-18
sources: []
links: []
unknowns: []
schema: 1
url: https://code.claude.com/docs/en/context-window
domains: [code.claude.com]
feeds: [harness]
fetch:
  method: plain
  machine_readable: https://code.claude.com/docs/en/context-window.md
extract: "The table under the heading What survives compaction gives, per mechanism, whether it reloads from disk, reloads on demand or is summarised; the lines after it say how invoked skill bodies come back."
verify: "Compared with the troubleshooting section on lost instructions after /compact in the memory page."
cadence: weekly
watch_for: "The table lists mechanisms by name; a new row is a new fact about what reloads."
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-18"
provenance:
  - change: "2026-12-18"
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

Recipe, as run on 2026-12-18: a plain HTTPS GET of the Markdown version returns text/markdown.

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://code.claude.com/docs/en/context-window.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.7.1 and its default user agent, curl/8.7.1, with no other header, following redirects.

## source/claude-code-mcp

---
id: source/claude-code-mcp
type: source
title: "Claude Code MCP page"
summary: "Claude Code as an MCP client: its transports, the configuration scopes and files, and the approval of project servers."
aliases: [claude code mcp]
status: current
observed_on: 2026-12-18
sources: []
links: []
unknowns: []
schema: 1
url: https://code.claude.com/docs/en/mcp
domains: [code.claude.com]
feeds: [harness]
fetch:
  method: plain
  machine_readable: https://code.claude.com/docs/en/mcp.md
extract: "The four install options give the transports (HTTP, SSE, stdio, WebSocket); the scope table and its sections give where local, project and user servers are stored; the server status list gives the approval state of project servers."
verify: "No second vendor page."
cadence: weekly
watch_for: "SSE is marked deprecated. streamable-http is accepted as another name for http in the JSON configuration."
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-18"
provenance:
  - change: "2026-12-18"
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

Recipe, as run on 2026-12-18: a plain HTTPS GET of the Markdown version returns text/markdown.

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://code.claude.com/docs/en/mcp.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.7.1 and its default user agent, curl/8.7.1, with no other header, following redirects.

## source/claude-code-memory

---
id: source/claude-code-memory
type: source
title: "Claude Code memory page"
summary: "How Claude Code loads CLAUDE.md and AGENTS.md files, their order, imports and size limits, and where its auto memory lives."
aliases: [claude code memory, claude.md, claude code agents.md]
status: current
observed_on: 2026-12-18
sources: []
links: []
unknowns: []
schema: 1
url: https://code.claude.com/docs/en/memory
domains: [code.claude.com]
feeds: [harness]
fetch:
  method: plain
  machine_readable: https://code.claude.com/docs/en/memory.md
extract: "The Markdown version gives the instruction file locations and load order, the AGENTS.md table and its setting, the @path import rule and its hop limit, the external import approval, the auto memory default and storage path, the MEMORY.md load limit, and the per-file size limits."
verify: "The compaction rows are compared with the context window page. No second vendor page gives the load order."
cadence: weekly
watch_for: "The AGENTS.md rules changed in 2.1.277, 2.1.281 and 2.1.285; the page names each version. The per-file limit depends on the context window and the model."
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-18"
provenance:
  - change: "2026-12-18"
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

Recipe, as run on 2026-12-18: a plain HTTPS GET of the Markdown version returns text/markdown.

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://code.claude.com/docs/en/memory.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.7.1 and its default user agent, curl/8.7.1, with no other header, following redirects.

## source/claude-code-skills

---
id: source/claude-code-skills
type: source
title: "Claude Code skills page"
summary: "Claude Code skills: the Agent Skills standard they follow and the folders they load from."
aliases: [claude code skills, skill.md]
status: current
observed_on: 2026-12-18
sources: []
links: []
unknowns: []
schema: 1
url: https://code.claude.com/docs/en/skills
domains: [code.claude.com]
feeds: [harness]
fetch:
  method: plain
  machine_readable: https://code.claude.com/docs/en/skills.md
extract: "The Markdown version states that skills follow the Agent Skills open standard, and its table of skill locations gives the enterprise, personal, project, nested, additional directory and plugin folders; the next section says how far up project skills are found."
verify: "No second vendor page; agentskills.io names the standard only."
cadence: weekly
watch_for: "The location table and the discovery sections name the versions some rules start at, such as 2.1.277 for worktrees."
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-18"
provenance:
  - change: "2026-12-18"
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

Recipe, as run on 2026-12-18: a plain HTTPS GET of the Markdown version returns text/markdown.

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://code.claude.com/docs/en/skills.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.7.1 and its default user agent, curl/8.7.1, with no other header, following redirects.

## source/codex-agents-md

---
id: source/codex-agents-md
type: source
title: "Codex AGENTS.md page"
summary: "How Codex finds AGENTS.md files, the order it joins them in, the fallback names and the size cap."
aliases: [codex agents.md, agents.override.md]
status: current
observed_on: 2026-12-18
sources: []
links: []
unknowns: []
schema: 1
url: https://learn.chatgpt.com/docs/agent-configuration/agents-md
domains: [learn.chatgpt.com]
feeds: [harness]
fetch:
  method: plain
  machine_readable: https://learn.chatgpt.com/docs/agent-configuration/agents-md.md
extract: "The section How Codex discovers guidance gives the global and project scopes, one file per folder, the merge order, the empty-file rule and project_doc_max_bytes with its default; the fallback section gives project_doc_fallback_filenames."
verify: "Compared with the Project instructions discovery section of the advanced configuration page."
cadence: weekly
watch_for: "This page calls project_doc_max_bytes a cap on the combined size; the advanced configuration page says how much is read from each file. The configuration reference (learn.chatgpt.com/docs/config-file/config-reference.md) is watched with it, not cited. The older developers.openai.com Codex guide redirects to learn.chatgpt.com."
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-18"
provenance:
  - change: "2026-12-18"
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

Recipe, as run on 2026-12-18: a plain HTTPS GET of the Markdown version returns text/markdown.

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://learn.chatgpt.com/docs/agent-configuration/agents-md.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.7.1 and its default user agent, curl/8.7.1, with no other header, following redirects.

## source/codex-config-advanced

---
id: source/codex-config-advanced
type: source
title: "Codex advanced configuration page"
summary: "Advanced Codex settings, among them the two settings of project instructions discovery."
aliases: [codex advanced configuration, codex config advanced]
status: current
observed_on: 2026-12-18
sources: []
links: []
unknowns: []
schema: 1
url: https://learn.chatgpt.com/docs/config-file/config-advanced
domains: [learn.chatgpt.com]
feeds: [harness]
fetch:
  method: plain
  machine_readable: https://learn.chatgpt.com/docs/config-file/config-advanced.md
extract: "The section Project instructions discovery gives what project_doc_max_bytes and project_doc_fallback_filenames do."
verify: "Compared with the AGENTS.md page, which states the cap differently."
cadence: weekly
watch_for: "A long page; only the section Project instructions discovery is read."
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-18"
provenance:
  - change: "2026-12-18"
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

Recipe, as run on 2026-12-18: a plain HTTPS GET of the Markdown version returns text/markdown.

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://learn.chatgpt.com/docs/config-file/config-advanced.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.7.1 and its default user agent, curl/8.7.1, with no other header, following redirects.

## source/codex-mcp

---
id: source/codex-mcp
type: source
title: "Codex MCP page"
summary: "Codex as an MCP client: the two server kinds it supports and where they are configured."
aliases: [codex mcp]
status: current
observed_on: 2026-12-18
sources: []
links: []
unknowns: []
schema: 1
url: https://learn.chatgpt.com/docs/extend/mcp
domains: [learn.chatgpt.com]
feeds: [harness]
fetch:
  method: plain
  machine_readable: https://learn.chatgpt.com/docs/extend/mcp.md
extract: "The list of supported server kinds gives STDIO and Streamable HTTP; the configuration section gives config.toml, the project file for trusted projects and the mcp_servers table."
verify: "No second vendor page."
cadence: weekly
watch_for: "Most of the page is about ChatGPT plugins; the Codex client part is near the end."
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-18"
provenance:
  - change: "2026-12-18"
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

Recipe, as run on 2026-12-18: a plain HTTPS GET of the Markdown version returns text/markdown.

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://learn.chatgpt.com/docs/extend/mcp.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.7.1 and its default user agent, curl/8.7.1, with no other header, following redirects.

## source/codex-memories

---
id: source/codex-memories
type: source
title: "Codex memories page"
summary: "Local Codex memories: off by default, where the files are kept, and how they are turned on and controlled."
aliases: [codex memories, codex memory]
status: current
observed_on: 2026-12-18
sources: []
links: []
unknowns: []
schema: 1
url: https://learn.chatgpt.com/docs/customization/memories
domains: [learn.chatgpt.com]
feeds: [harness]
fetch:
  method: plain
  machine_readable: https://learn.chatgpt.com/docs/customization/memories.md
extract: "The sections Local memory storage and Configure local memories give the default state, the folders under CODEX_HOME and the feature flag; the storage section says how the files are to be treated."
verify: "No second vendor page."
cadence: weekly
watch_for: "The page switches content by surface (app, CLI, IDE, web); the record reads the CLI parts."
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-18"
provenance:
  - change: "2026-12-18"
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

Recipe, as run on 2026-12-18: a plain HTTPS GET of the Markdown version returns text/markdown.

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://learn.chatgpt.com/docs/customization/memories.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.7.1 and its default user agent, curl/8.7.1, with no other header, following redirects.

## source/codex-releases

---
id: source/codex-releases
type: source
title: "Codex releases on GitHub"
summary: "The latest release of the Codex command line, from the release list of the openai/codex repository: its tag and publication time."
aliases: [codex releases, codex version]
status: current
observed_on: 2026-12-18
sources: []
links: []
unknowns: []
schema: 1
url: https://github.com/openai/codex/releases
domains: [github.com]
feeds: [harness]
fetch:
  method: plain
  machine_readable: https://api.github.com/repos/openai/codex/releases/latest
extract: "The JSON object's tag_name (rust-v followed by the version) and published_at (a UTC time). The version is the tag without its rust-v prefix."
verify: "No second source; the release list is the vendor's own."
cadence: daily
watch_for: "The JSON changes with every download count, so the snapshot holds only tag_name and published_at, never the whole response. The unauthenticated GitHub API allows few requests an hour per address."
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-18"
provenance:
  - change: "2026-12-18"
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

Recipe, as run on 2026-12-18: a plain HTTPS GET of the latest-release address of the GitHub REST API returns application/json.

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://api.github.com/repos/openai/codex/releases/latest`, one LF, then the characters `tag_name: ` and the value of tag_name, one LF, then the characters `published_at: ` and the value of published_at as the response writes it, one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite. The rest of the response (assets, download counts, the release notes) is not part of the snapshot.

Every request of this recipe was made with curl 8.7.1 and its default user agent, curl/8.7.1, with no other header, following redirects.

## source/codex-skills

---
id: source/codex-skills
type: source
title: "Codex skills page"
summary: "Codex agent skills: the open standard they follow and the folders Codex reads them from."
aliases: [codex skills, codex agent skills]
status: current
observed_on: 2026-12-18
sources: []
links: []
unknowns: []
schema: 1
url: https://learn.chatgpt.com/docs/build-skills
domains: [learn.chatgpt.com]
feeds: [harness]
fetch:
  method: plain
  machine_readable: https://learn.chatgpt.com/docs/build-skills.md
extract: "The opening names the open agent skills standard; the table of skill scopes gives the REPO, USER, ADMIN and SYSTEM locations, and the line above it how far up repository folders are scanned."
verify: "No second vendor page; agentskills.io names the standard only."
cadence: weekly
watch_for: "The page covers ChatGPT and Codex; the scope table is the Codex part."
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-18"
provenance:
  - change: "2026-12-18"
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

Recipe, as run on 2026-12-18: a plain HTTPS GET of the Markdown version returns text/markdown.

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://learn.chatgpt.com/docs/build-skills.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.7.1 and its default user agent, curl/8.7.1, with no other header, following redirects.
