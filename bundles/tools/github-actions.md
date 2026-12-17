# Bundle: tools, ecosystem github-actions

Whole records of type tool in id order, 3 records from tool/github-actions/actions/checkout/7.0.1 to tool/github-actions/actions/setup-node/6.5.0. Each record follows a heading that names its id, as its file reads in this release; a relative link in a record is relative to that file.

## tool/github-actions/actions/checkout/7.0.1

---
id: tool/github-actions/actions/checkout/7.0.1
type: tool
title: "actions/checkout 7.0.1 (GitHub Action)"
summary: "actions/checkout 7.0.1 at its release commit: fetches the repository; by default it leaves the job's token in a Git credentials file that later steps can read."
aliases: ["actions/checkout", "checkout 7.0.1", "checkout v7", "actions checkout"]
status: current
observed_on: 2026-12-17
sources:
  - id: source/public-review-github-actions-core
    retrieved: 2026-12-17T00:27:21Z
    snapshot_sha256: "7e8f95d33a1703e6db008aa0e2b80925be049696b485f4b51636aeda48dc326f"
    path: "../../../../../sources/public-review-github-actions-core.md"
    read_on: 2026-12-17
links: []
unknowns: []
schema: 1
ecosystem: github-actions
name: "actions/checkout"
version: "7.0.1"
integrity: "3d3c42e5aac5ba805825da76410c181273ba90b1"
audited: 2026-12-17
audit:
  install_scripts: 0
  capabilities: [network, process-spawn, file-write]
  source: github.com
  source_read: true
reviewed: 2026-12-17
reviewer: review-agent
verdict: pass-with-conditions
evidence: "Tag v7.0.1 and the moving tag v7 resolve to verified commit 3d3c42e5; action.yml and dist/index.js were read as text there. It runs git, or the REST API without git; persist-credentials true writes the token as an extra header into a credentials file for later steps. No other destination. No advisory in the GitHub database, with a positive control."
notes: "Released 2026-07-20 by GitHub in its own actions organisation. node24 runtime; the post step removes the credentials. The dist bundle was searched, not rebuilt from source."
risks: []
conditions:
  - "Pinned by the full commit SHA above with the version in a comment; a moving tag such as the major tag is not covered."
  - "persist-credentials false in every job that runs third-party code or holds another secret; token permissions as narrow as the job needs."
  - "Any new SHA, a patch release included, needs a new review."
advisories: []
lifecycle: active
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

| Field | Value |
|---|---|
| Verdict | pass with conditions |
| Pin | commit SHA above |
| Publisher | GitHub's own actions organisation |

## tool/github-actions/actions/github-script/9.0.0

---
id: tool/github-actions/actions/github-script/9.0.0
type: tool
title: "actions/github-script 9.0.0 (GitHub Action)"
summary: "actions/github-script 9.0.0 at its release commit: runs inline JavaScript with an authenticated GitHub client; safe only when the script text takes no event data."
aliases: ["actions/github-script", "github-script 9.0.0", "github-script v9", "actions github-script"]
status: current
observed_on: 2026-12-17
sources:
  - id: source/public-review-github-actions-core
    retrieved: 2026-12-17T00:27:21Z
    snapshot_sha256: "7e8f95d33a1703e6db008aa0e2b80925be049696b485f4b51636aeda48dc326f"
    path: "../../../../../sources/public-review-github-actions-core.md"
    read_on: 2026-12-17
links: []
unknowns: []
schema: 1
ecosystem: github-actions
name: "actions/github-script"
version: "9.0.0"
integrity: "3a2844b7e9c422d3c10d287c895573f7108da1b3"
audited: 2026-12-17
audit:
  install_scripts: 0
  capabilities: [network, dynamic-code, process-spawn]
  source: github.com
  source_read: true
reviewed: 2026-12-17
reviewer: review-agent
verdict: pass-with-conditions
evidence: "Tags v9.0.0 and v9 resolve to verified commit 3a2844b7; action.yml and dist/index.js were read as text there. The script input runs as an AsyncFunction with github, context, core, exec, glob, io and require in scope; the only destination is the GitHub API or base-url. No advisory in the GitHub database, with a positive control."
notes: "Released 2026-04-09 by GitHub; the tag object is unsigned, the commit verified. The action adds no sandbox: the risk is the script text. The dist bundle was searched, not rebuilt from source."
risks: []
conditions:
  - "Pinned by the full commit SHA above with the version in a comment; a moving tag such as the major tag is not covered."
  - "Fixed script text; event values reach it only through env, never through expressions inside script; permissions limited to what it calls; never pull_request_target with code from the pull request."
  - "Any new SHA, a patch release included, needs a new review."
advisories: []
lifecycle: active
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

| Field | Value |
|---|---|
| Verdict | pass with conditions |
| Pin | commit SHA above |
| Publisher | GitHub's own actions organisation |

## tool/github-actions/actions/setup-node/6.5.0

---
id: tool/github-actions/actions/setup-node/6.5.0
type: tool
title: "actions/setup-node 6.5.0 (GitHub Action)"
summary: "actions/setup-node 6.5.0, the commit the moving tag v6 points to: downloads Node without a checksum when the runner lacks it, and turns npm caching on by default."
aliases: ["actions/setup-node", "setup-node 6.5.0", "setup-node v6", "actions setup-node"]
status: current
observed_on: 2026-12-17
sources:
  - id: source/public-review-github-actions-core
    retrieved: 2026-12-17T00:27:21Z
    snapshot_sha256: "7e8f95d33a1703e6db008aa0e2b80925be049696b485f4b51636aeda48dc326f"
    path: "../../../../../sources/public-review-github-actions-core.md"
    read_on: 2026-12-17
links: []
unknowns: []
schema: 1
ecosystem: github-actions
name: "actions/setup-node"
version: "6.5.0"
integrity: "249970729cb0ef3589644e2896645e5dc5ba9c38"
audited: 2026-12-17
audit:
  install_scripts: 0
  capabilities: [network, process-spawn, file-write]
  source: github.com
  source_read: true
reviewed: 2026-12-17
reviewer: review-agent
verdict: pass-with-conditions
evidence: "The moving tag v6 and tag v6.5.0 resolve to verified commit 24997072; action.yml and both dist entries were read as text there. Node comes from the tool cache, else from a manifest on a moving branch or nodejs.org, with no checksum found. npm caching is on by default when package.json names npm. No advisory in the GitHub database, with a positive control."
notes: "Released 2026-07-14, the last v6 release; v7.2.0 is newer. Its post step saves the cache when the job succeeds. The dist bundles were searched, not rebuilt from source."
risks: []
conditions:
  - "Pinned by the full commit SHA above with the version in a comment; a moving tag such as the major tag is not covered."
  - "An exact node-version, check-latest false, no mirror; package-manager-cache false and no cache input in any job that holds a deploy token."
  - "Any new SHA, a patch release included, needs a new review."
advisories: []
lifecycle: active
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

| Field | Value |
|---|---|
| Verdict | pass with conditions |
| Pin | commit SHA above |
| Publisher | GitHub's own actions organisation |
