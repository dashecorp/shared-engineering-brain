# Bundle: sources, first letter of the name p

Whole records of type source in id order, 14 records from source/public-review-axe-core-4-14-1 to source/public-review-xterm-node-pty. Each record follows a heading that names its id, as its file reads in this release; a relative link in a record is relative to that file.

## source/public-review-axe-core-4-14-1

---
id: source/public-review-axe-core-4-14-1
type: source
title: "Public review copy: axe-core 4.14.1"
summary: "A stripped public copy, kept in this brain, of a private review of the npm package axe-core 4.14.1 as a dev and test dependency."
aliases: ["axe-core review", "axe-core 4.14.1 review"]
status: current
observed_on: 2026-12-16
sources: []
links: []
unknowns: [fetch.machine_readable]
schema: 1
url: https://github.com/dashecorp/shared-engineering-brain/blob/main/reviews/axe-core-4-14-1.md
domains: [github.com]
feeds: [tool]
fetch:
  method: plain
  machine_readable: null
extract: "The file is a stripped public copy of a private security review, written by the reviewer and kept in this brain at reviews/axe-core-4-14-1.md. The verdicts, the pins, the findings and the conditions are read from it."
verify: "The copy ships in each release next to the records that cite it, and the SHA-256 of its bytes as they are is the snapshot_sha256 those records state; brain-check compares the two on every change. The private original is not public, so no second public source is used for the verdicts."
cadence: weekly
watch_for: "The address is the copy's place in the public mirror, which answers only once the mirror is public; until then the copy is read from the release. The address names main, so the bytes are pinned by the snapshot_sha256 of the records, not by the address."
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

Recipe, as run on 2026-12-16:

1. The copy is the file `reviews/axe-core-4-14-1.md` of this brain's release (`public/reviews/` in the source). Once the mirror is public, the raw view of the address (the same path with `raw` in place of `blob`) returns the same bytes over plain HTTPS.
2. The private review it was stripped from is dated 2026-12-01 and stays with its owner.

Snapshot, byte for byte: the file exactly as it stands, with no normalisation. Its SHA-256 is the snapshot_sha256 that tool records cite.

## source/public-review-biome-2-6-9

---
id: source/public-review-biome-2-6-9
type: source
title: "Public security review of Biome 2.6.9"
summary: "A public review file covering the npm packages @biomejs/biome, @biomejs/cli-linux-x64 and @biomejs/cli-linux-arm64 at 2.6.9."
aliases: ["biome review", "biome 2.6.9 review"]
status: current
observed_on: 2026-11-28
sources: []
links: []
unknowns: [fetch.machine_readable]
schema: 1
url: https://github.com/dashecorp/diagram-contracts/blob/04678a9116854ec86dbd38e4ac580d8f19e42969/docs/security/biome-review.md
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

## source/public-review-dotnet-sdk-10-0-404

---
id: source/public-review-dotnet-sdk-10-0-404
type: source
title: "Public security review of the .NET SDK 10.0.404"
summary: "A public review file covering the Microsoft .NET SDK 10.0.404 Linux arm64 and x64 tarballs."
aliases: ["dotnet sdk review", ".NET SDK 10.0.404 review"]
status: current
observed_on: 2026-11-28
sources: []
links: []
unknowns: [fetch.machine_readable]
schema: 1
url: https://github.com/dashecorp/diagram-contracts/blob/04678a9116854ec86dbd38e4ac580d8f19e42969/docs/security/dotnet-sdk-review.md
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

## source/public-review-github-actions-core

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

## source/public-review-java-toolchain

---
id: source/public-review-java-toolchain
type: source
title: "Public security review of the Java toolchain"
summary: "A public review file covering the Eclipse Temurin JDK 25.0.5.1+2 Linux aarch64 and x64 tarballs."
aliases: ["temurin jdk review", "java toolchain review"]
status: current
observed_on: 2026-11-28
sources: []
links: []
unknowns: [fetch.machine_readable]
schema: 1
url: https://github.com/dashecorp/diagram-contracts/blob/04678a9116854ec86dbd38e4ac580d8f19e42969/docs/security/java-toolchain-review.md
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

## source/public-review-junit-sqlite-jdbc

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

## source/public-review-kokoro-onnx-0-4-7

---
id: source/public-review-kokoro-onnx-0-4-7
type: source
title: "Public review copy: kokoro-onnx 0.4.7"
summary: "A stripped public copy, kept in this brain, of a private review of the PyPI packages kokoro-onnx 0.4.7, espeakng-loader 0.2.4 and phonemizer-fork 3.3.1 and the Kokoro v1.0 model files."
aliases: ["kokoro-onnx review", "kokoro review"]
status: current
observed_on: 2026-12-16
sources: []
links: []
unknowns: [fetch.machine_readable]
schema: 1
url: https://github.com/dashecorp/shared-engineering-brain/blob/main/reviews/kokoro-onnx-0-4-7.md
domains: [github.com]
feeds: [tool]
fetch:
  method: plain
  machine_readable: null
extract: "The file is a stripped public copy of a private security review, written by the reviewer and kept in this brain at reviews/kokoro-onnx-0-4-7.md. The verdicts, the pins, the findings and the conditions are read from it."
verify: "The copy ships in each release next to the records that cite it, and the SHA-256 of its bytes as they are is the snapshot_sha256 those records state; brain-check compares the two on every change. The private original is not public, so no second public source is used for the verdicts."
cadence: weekly
watch_for: "The address is the copy's place in the public mirror, which answers only once the mirror is public; until then the copy is read from the release. The address names main, so the bytes are pinned by the snapshot_sha256 of the records, not by the address."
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

Recipe, as run on 2026-12-16:

1. The copy is the file `reviews/kokoro-onnx-0-4-7.md` of this brain's release (`public/reviews/` in the source). Once the mirror is public, the raw view of the address (the same path with `raw` in place of `blob`) returns the same bytes over plain HTTPS.
2. The private review it was stripped from is dated 2026-11-16 and stays with its owner.

Snapshot, byte for byte: the file exactly as it stands, with no normalisation. Its SHA-256 is the snapshot_sha256 that tool records cite.

## source/public-review-mermaid-12-3-0

---
id: source/public-review-mermaid-12-3-0
type: source
title: "Public review copy: Mermaid 12.3.0 for static sites"
summary: "A stripped public copy, kept in this brain, of a private review of mermaid 12.3.0, @mermaid-js/mermaid-cli 12.2.0 and puppeteer 25.19.0 for build-time diagrams."
aliases: ["mermaid review", "mermaid 12.3.0 review"]
status: current
observed_on: 2026-12-16
sources: []
links: []
unknowns: [fetch.machine_readable]
schema: 1
url: https://github.com/dashecorp/shared-engineering-brain/blob/main/reviews/mermaid-12-3-0.md
domains: [github.com]
feeds: [tool]
fetch:
  method: plain
  machine_readable: null
extract: "The file is a stripped public copy of a private security review, written by the reviewer and kept in this brain at reviews/mermaid-12-3-0.md. The verdicts, the pins, the findings and the conditions are read from it."
verify: "The copy ships in each release next to the records that cite it, and the SHA-256 of its bytes as they are is the snapshot_sha256 those records state; brain-check compares the two on every change. The private original is not public, so no second public source is used for the verdicts."
cadence: weekly
watch_for: "The address is the copy's place in the public mirror, which answers only once the mirror is public; until then the copy is read from the release. The address names main, so the bytes are pinned by the snapshot_sha256 of the records, not by the address."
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

Recipe, as run on 2026-12-16:

1. The copy is the file `reviews/mermaid-12-3-0.md` of this brain's release (`public/reviews/` in the source). Once the mirror is public, the raw view of the address (the same path with `raw` in place of `blob`) returns the same bytes over plain HTTPS.
2. The private review it was stripped from is dated 2026-12-10 and stays with its owner.

Snapshot, byte for byte: the file exactly as it stands, with no normalisation. Its SHA-256 is the snapshot_sha256 that tool records cite.

## source/public-review-nuget-mstest-sqlite

---
id: source/public-review-nuget-mstest-sqlite
type: source
title: "Public security review of MSTest and Microsoft.Data.Sqlite"
summary: "A public review file covering MSTest 4.5.3, Microsoft.Data.Sqlite 10.0.15 and SQLitePCLRaw 2.1.14."
aliases: ["mstest review", "microsoft.data.sqlite review"]
status: current
observed_on: 2026-11-28
sources: []
links: []
unknowns: [fetch.machine_readable]
schema: 1
url: https://github.com/dashecorp/diagram-contracts/blob/04678a9116854ec86dbd38e4ac580d8f19e42969/docs/security/nuget-mstest-sqlite-review.md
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

## source/public-review-quartz-5-1-0

---
id: source/public-review-quartz-5-1-0
type: source
title: "Public review copy: Quartz 5.1.0 for a public site built in CI"
summary: "A stripped public copy, kept in this brain, of a private review of Quartz 5.1.0, its lockfile and plugins, and the patched graph plugin with vendored d3 and pixi.js."
aliases: ["quartz review", "quartz 5.1.0 review"]
status: current
observed_on: 2026-12-16
sources: []
links: []
unknowns: [fetch.machine_readable]
schema: 1
url: https://github.com/dashecorp/shared-engineering-brain/blob/main/reviews/quartz-5-1-0.md
domains: [github.com]
feeds: [tool]
fetch:
  method: plain
  machine_readable: null
extract: "The file is a stripped public copy of a private security review, written by the reviewer and kept in this brain at reviews/quartz-5-1-0.md. The verdicts, the pins, the findings and the conditions are read from it."
verify: "The copy ships in each release next to the records that cite it, and the SHA-256 of its bytes as they are is the snapshot_sha256 those records state; brain-check compares the two on every change. The private original is not public, so no second public source is used for the verdicts."
cadence: weekly
watch_for: "The address is the copy's place in the public mirror, which answers only once the mirror is public; until then the copy is read from the release. The address names main, so the bytes are pinned by the snapshot_sha256 of the records, not by the address."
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

Recipe, as run on 2026-12-16:

1. The copy is the file `reviews/quartz-5-1-0.md` of this brain's release (`public/reviews/` in the source). Once the mirror is public, the raw view of the address (the same path with `raw` in place of `blob`) returns the same bytes over plain HTTPS.
2. The private review it was stripped from is dated 2026-11-11 and stays with its owner.

Snapshot, byte for byte: the file exactly as it stands, with no normalisation. Its SHA-256 is the snapshot_sha256 that tool records cite.

## source/public-review-typescript

---
id: source/public-review-typescript
type: source
title: "Public security review of TypeScript 6.0.3 and 7.0.2"
summary: "A public review file covering the npm package typescript at 6.0.3 and 7.0.2, and the 7.0.2 platform packages for Linux x64 and arm64."
aliases: ["typescript review", "typescript 6.0.3 review"]
status: current
observed_on: 2026-12-15
sources: []
links: []
unknowns: [fetch.machine_readable]
schema: 1
url: https://github.com/dashecorp/diagram-contracts/blob/c03cbdae2aa99bfc85f36083f7fb1cbfebc002d7/docs/security/typescript-review.md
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

Recipe, as run on 2026-12-15:

1. The address is a file page of a public repository. Its raw view (the same path with `raw` in place of `blob`) returns the file bytes over plain HTTPS. No browser is needed.
2. The commit named in the address is c03cbdae2aa99bfc85f36083f7fb1cbfebc002d7.

Snapshot, byte for byte: the file exactly as served, with no normalisation. Its SHA-256 is the snapshot_sha256 that tool records cite.

## source/public-review-typescript-addendum-v6

---
id: source/public-review-typescript-addendum-v6
type: source
title: "Public addendum to the TypeScript review: the parser API of 6.0.3"
summary: "A public addendum to the TypeScript review covering the parser calls, the module load, the hash pin and the lockfile check of typescript 6.0.3."
aliases: ["typescript review addendum", "typescript 6.0.3 parser review"]
status: current
observed_on: 2026-12-15
sources: []
links: []
unknowns: [fetch.machine_readable]
schema: 1
url: https://github.com/dashecorp/diagram-contracts/blob/c03cbdae2aa99bfc85f36083f7fb1cbfebc002d7/docs/security/typescript-review-addendum-v6.md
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

Recipe, as run on 2026-12-15:

1. The address is a file page of a public repository. Its raw view (the same path with `raw` in place of `blob`) returns the file bytes over plain HTTPS. No browser is needed.
2. The commit named in the address is c03cbdae2aa99bfc85f36083f7fb1cbfebc002d7.

Snapshot, byte for byte: the file exactly as served, with no normalisation. Its SHA-256 is the snapshot_sha256 that tool records cite.

## source/public-review-wrangler-4-171-0

---
id: source/public-review-wrangler-4-171-0
type: source
title: "Public review copy: wrangler 4.171.0 for Cloudflare Pages deploys from CI"
summary: "A stripped public copy, kept in this brain, of a security review of the npm package wrangler 4.171.0, its dependency closure, telemetry and token use for pages deploy."
aliases: ["wrangler review", "wrangler 4.171.0 review"]
status: current
observed_on: 2026-12-17
sources: []
links: []
unknowns: [fetch.machine_readable]
schema: 1
url: https://github.com/dashecorp/shared-engineering-brain/blob/main/reviews/wrangler-4-171-0.md
domains: [github.com]
feeds: [tool]
fetch:
  method: plain
  machine_readable: null
extract: "The file is a stripped public copy of a security review, written by the reviewer and kept in this brain at reviews/wrangler-4-171-0.md. The verdicts, the pins, the findings and the conditions are read from it."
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

1. The copy is the file `reviews/wrangler-4-171-0.md` of this brain's release (`public/reviews/` in the source). Once the mirror is public, the raw view of the address (the same path with `raw` in place of `blob`) returns the same bytes over plain HTTPS.
2. The review it was taken from is dated 2026-12-17 and stays with its owner.

Snapshot, byte for byte: the file exactly as it stands, with no normalisation. Its SHA-256 is the snapshot_sha256 that tool records cite.

## source/public-review-xterm-node-pty

---
id: source/public-review-xterm-node-pty
type: source
title: "Public review copy: xterm.js 6.0.0 and node-pty 1.1.0"
summary: "A stripped public copy, kept in this brain, of a private review of the npm packages @xterm/xterm 6.0.0, @xterm/addon-fit 0.11.0, node-pty 1.1.0 and node-addon-api 7.1.1."
aliases: ["xterm review", "node-pty review"]
status: current
observed_on: 2026-12-16
sources: []
links: []
unknowns: [fetch.machine_readable]
schema: 1
url: https://github.com/dashecorp/shared-engineering-brain/blob/main/reviews/xterm-6-0-0-node-pty-1-1-0.md
domains: [github.com]
feeds: [tool]
fetch:
  method: plain
  machine_readable: null
extract: "The file is a stripped public copy of a private security review, written by the reviewer and kept in this brain at reviews/xterm-6-0-0-node-pty-1-1-0.md. The verdicts, the pins, the findings and the conditions are read from it."
verify: "The copy ships in each release next to the records that cite it, and the SHA-256 of its bytes as they are is the snapshot_sha256 those records state; brain-check compares the two on every change. The private original is not public, so no second public source is used for the verdicts."
cadence: weekly
watch_for: "The address is the copy's place in the public mirror, which answers only once the mirror is public; until then the copy is read from the release. The address names main, so the bytes are pinned by the snapshot_sha256 of the records, not by the address."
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

Recipe, as run on 2026-12-16:

1. The copy is the file `reviews/xterm-6-0-0-node-pty-1-1-0.md` of this brain's release (`public/reviews/` in the source). Once the mirror is public, the raw view of the address (the same path with `raw` in place of `blob`) returns the same bytes over plain HTTPS.
2. The private review it was stripped from is dated 2026-12-10 and stays with its owner.

Snapshot, byte for byte: the file exactly as it stands, with no normalisation. Its SHA-256 is the snapshot_sha256 that tool records cite.
