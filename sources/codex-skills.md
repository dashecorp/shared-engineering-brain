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
