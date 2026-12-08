---
id: source/public-review-junit-sqlite-jdbc
type: source
title: "Public security review of JUnit and sqlite-jdbc"
summary: "A public review file covering the JUnit console standalone jar 6.1.3 and xerial sqlite-jdbc 3.54.1.0."
aliases: ["junit review", "sqlite-jdbc review"]
status: current
observed_on: 2026-11-28
sources: []
links: []
unknowns: [fetch.machine_readable]
schema: 1
url: https://github.com/dashecorp/diagram-contracts/blob/04678a9116854ec86dbd38e4ac580d8f19e42969/docs/security/junit-sqlite-jdbc-review.md
domains: [github.com]
feeds: [tool]
fetch:
  method: plain
  machine_readable: null
extract: "The page is one Markdown review file in a public repository, pinned to one commit. The verdict table, the artifact pins, the conditions and the advisory section are read from it."
verify: "The file bytes read from git at the pinned commit are compared with the bytes the raw view of the address serves; the two SHA-256 values agree. No second public source is used for the verdicts."
cadence: weekly
watch_for: "The address names a commit, so its bytes cannot change. A later revision of the review is a new commit and needs a new address and a new source record."
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-07"
provenance:
  - change: "2026-12-07"
    written:
      by: writing-agent
      model: "unknown"
      effort: "unknown"
      harness: codex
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
  - change: "2026-11-28"
    written:
      by: writing-agent
      model: "claude-sonnet-5-5"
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

Recipe, as run on 2026-11-28:

1. The address is a file page of a public repository. Its raw view (the same path with `raw` in place of `blob`) returns the file bytes over plain HTTPS. No browser is needed.
2. The commit named in the address is 04678a9116854ec86dbd38e4ac580d8f19e42969.

Snapshot, byte for byte: the file exactly as served, with no normalisation. Its SHA-256 is the snapshot_sha256 that tool records cite.
