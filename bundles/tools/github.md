# Bundle: tools, ecosystem github

Whole records of type tool in id order, 1 record from tool/github/quartz/5.1.0 to tool/github/quartz/5.1.0. Each record follows a heading that names its id, as its file reads in this release; a relative link in a record is relative to that file.

## tool/github/quartz/5.1.0

---
id: tool/github/quartz/5.1.0
type: tool
title: "Quartz 5.1.0 (static site generator, from its Git repository)"
summary: "Quartz 5.1.0 at its release commit: reviewed for a small public site built offline in CI with seven plugins and a patched graph; its default configuration fails."
aliases: ["quartz", "quartz 5.1.0", "quartz v5"]
status: current
observed_on: 2026-12-16
sources:
  - id: source/public-review-quartz-5-1-0
    retrieved: 2026-12-16T00:49:56Z
    snapshot_sha256: "7fd3cf3b704d00ebb957b36752dcc1281ff3ee2c56f8ab7b64f4060e5f43cd24"
    path: "../../../../sources/public-review-quartz-5-1-0.md"
    read_on: 2026-12-16
links: []
unknowns: []
schema: 1
ecosystem: github
name: "jackyzha0/quartz"
version: "5.1.0"
integrity: "2ec28ddd04984d4827b5e1718a9d85f20eced38a"
audited: 2026-11-11
audit:
  install_scripts: 0
  capabilities: [build-time-code, network, process-spawn, native-code]
  source: github.com
  source_read: true
reviewed: 2026-11-11
reviewer: review-agent
verdict: pass-with-conditions
evidence: "Read as text at release commit 2ec28ddd (tag v5.1.0, tree 9353a532), with the 46 plugin packages at their gitHead; an independent reviewer confirmed the main claims. The 509 lockfile entries match the registry's integrity; OSV 0 for all 499 pairs. Three have install scripts (esbuild, @parcel/watcher, fsevents), none needed with scripts off. Nothing was installed or run."
notes: "Used as a Git checkout, not from npm; the tag is unsigned. One active maintainer, no review, reporting off."
risks: []
conditions:
  - "Commit and tree hash pinned; npm ci --ignore-scripts from the tag's lockfile, dev and optional packages kept; a lockfile change is a new review."
  - "Exactly content-page 1.0.3, tag-page 1.0.5, tag-list 1.0.3, backlinks 1.0.3, search 1.0.3, github-flavored-markdown 2.1.1 and graph 1.0.3, npm sources only; stock quartz.ts, no quartz.lock.json or .quartz folder."
  - "Analytics null, local fonts without CDN caching, the site's own baseUrl, no layout groups, externalLinkIcon false."
  - "Both graph dist files patched to load vendored d3 7.9.0 and pixi.js 8.22.0 with its unsafe-eval package, hashes checked; transcoder URLs exempt only by file hash."
  - "The cdnjs preconnect line and the giscus folder deleted."
  - "Built with CI=true by bootstrap-cli.mjs into a fresh folder, never npx, npm scripts, serve, watch or plugin commands; no permissions, secrets or network."
  - "A content gate: frontmatter opening exactly ---, a key allowlist, a tag pattern, raw HTML escaped, remote images dropped."
  - "An output gate refusing outside references; a page policy with per-page script hashes, no unsafe-eval, worker-src none."
  - "No Mermaid through obsidian-flavored-markdown. Any version change needs a new review."
advisories: []
lifecycle: active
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

| Field | Value |
|---|---|
| Verdict | pass with conditions; default configuration fails |
| Pin | release commit above |
| Graph plugin | fails as published; passes patched |
