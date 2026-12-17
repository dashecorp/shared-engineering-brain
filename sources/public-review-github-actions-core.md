---
id: source/public-review-github-actions-core
type: source
title: "Public review copy: actions/checkout, actions/setup-node and actions/github-script"
summary: "A stripped public copy, kept in this brain, of a security review of three of GitHub's own actions at checkout 7.0.1, setup-node 6.5.0 and github-script 9.0.0, pinned by commit."
aliases: ["github actions review", "checkout setup-node github-script review"]
status: current
observed_on: 2026-12-17
sources: []
links: []
unknowns: [fetch.machine_readable]
schema: 1
url: https://github.com/dashecorp/shared-engineering-brain/blob/main/reviews/github-actions-checkout-setup-node-github-script.md
domains: [github.com]
feeds: [tool]
fetch:
  method: plain
  machine_readable: null
extract: "The file is a stripped public copy of a security review, written by the reviewer and kept in this brain at reviews/github-actions-checkout-setup-node-github-script.md. The verdicts, the pins, the findings and the conditions are read from it."
verify: "The copy ships in each release next to the records that cite it, and the SHA-256 of its bytes as they are is the snapshot_sha256 those records state; brain-check compares the two on every change. The full review is not public, so no second public source is used for the verdicts."
cadence: weekly
watch_for: "The address is the copy's place in the public mirror, which answers only once the mirror is public; until then the copy is read from the release. The address names main, so the bytes are pinned by the snapshot_sha256 of the records, not by the address."
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-17"
provenance:
  - change: "2026-12-17"
    written:
      by: writing-agent
      model: "claude-opus-5-5"
      effort: "medium"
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

Recipe, as run on 2026-12-17:

1. The copy is the file `reviews/github-actions-checkout-setup-node-github-script.md` of this brain's release (`public/reviews/` in the source). Once the mirror is public, the raw view of the address (the same path with `raw` in place of `blob`) returns the same bytes over plain HTTPS.
2. The review it was taken from is dated 2026-12-17 and stays with its owner.

Snapshot, byte for byte: the file exactly as it stands, with no normalisation. Its SHA-256 is the snapshot_sha256 that tool records cite.
