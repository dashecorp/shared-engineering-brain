# Bundle: sources, first letter of the name p

Whole records of type source in id order, 5 records from source/public-review-biome-2-6-9 to source/public-review-nuget-mstest-sqlite. Each record follows a heading that names its id, as its file reads in this release; a relative link in a record is relative to that file.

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
