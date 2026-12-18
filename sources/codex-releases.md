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
