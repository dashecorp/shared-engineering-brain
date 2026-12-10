# Bundle: tools

Whole records of type tool in id order, 13 records from tool/maven/org.junit.platform/junit-platform-console-standalone/6.1.3 to tool/tarball/temurin-jdk-linux-x64/25.0.5.1_2. Each record follows a heading that names its id, as its file reads in this release; a relative link in a record is relative to that file.

## tool/maven/org.junit.platform/junit-platform-console-standalone/6.1.3

---
id: tool/maven/org.junit.platform/junit-platform-console-standalone/6.1.3
type: tool
title: "JUnit console standalone 6.1.3"
summary: "junit-platform-console-standalone 6.1.3: the single JUnit launcher jar bundling 16 artifacts, no native code; reviewed with the Jupiter engine only."
aliases: ["junit console standalone", "junit 6.1.3", "\"org.junit.platform:junit-platform-console-standalone\""]
status: current
observed_on: 2026-11-28
sources:
  - id: source/public-review-junit-sqlite-jdbc
    retrieved: 2026-11-28T17:08:57Z
    snapshot_sha256: "2760a20f96d2b2f15f7827aad1da3fef08de2835ad82f13ce24b0370f61c3748"
    path: "../../../../../sources/public-review-junit-sqlite-jdbc.md"
    read_on: 2026-11-28
links: [tool/maven/org.xerial/sqlite-jdbc/3.54.1.0]
unknowns: [audit.install_scripts]
schema: 1
ecosystem: maven
name: "org.junit.platform/junit-platform-console-standalone"
version: "6.1.3"
integrity: sha256:e62b96ac475dbcde8599ea905d088f65d90778f86e259b856a49fa5c4ea256ec
audited: 2026-11-28
audit:
  install_scripts: null
  capabilities: [file-write, reflection]
  source: repo1.maven.org
  source_read: true
reviewed: 2026-11-28
reviewer: review-agent
verdict: pass-with-conditions
evidence: "Central SHA-1, SHA-256, SHA-512 and MD5 recomputed and equal. PGP signature valid against the project key FF6E2C001948C5F2F38B0CC385911F425EC61B51, which the project's key file lists, with a BADSIG negative control. GitHub SLSA provenance verified against tag r6.1.3 at commit f59f60d2, with a wrong-tag negative control. Jar contents listed; source read at the tag. Nothing was executed."
notes: "Bundles JUnit 4.13.2 and the Vintage and Suite engines, which the conditions exclude. GHSA-m43g-m425-p68x (CVE-2025-53103, open test report leaking Git credentials) affects 5.12.0 to 5.13.1, not 6.1.3, and that listener is off by default. Published 2026-08-07. Maven Central lists 6.2.0-M1, a milestone that was not reviewed."
risks: []
conditions:
  - "The jar is pinned by SHA-256 and checked before use; a mismatch is a new review, never a hash update. No other JUnit, Hamcrest or assertion-library artifact is used."
  - "Only the Jupiter engine is selected. The Vintage and Suite engines are excluded, and the reporting listeners (open test report with its Git data, unique-id tracking) are set off explicitly. The JFR module is kept out of the module set."
  - "The launch command is fixed: no report directory, no config resource, no argument file and no argument from the repository."
  - "The test class path holds only compiled classes: no junit-platform.properties, no META-INF/services files and no test resources, so no configuration, listener, filter or extension can be planted."
  - "A run passes only when the exit code is 0 and the summary shows tests found equal to tests successful equal to the expected count, with none failed, aborted or skipped."
  - "Compile and test run offline from the hash-checked local jar. Expiry 2027-05-28 or earlier on any re-review trigger."
advisories: []
lifecycle: active
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-10"
provenance:
  - change: "2026-12-10"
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

| Field | Value |
|---|---|
| Verdict | pass with conditions |
| Native code | none |
| License | EPL-2.0 |

## tool/maven/org.xerial/sqlite-jdbc/3.54.1.0

---
id: tool/maven/org.xerial/sqlite-jdbc/3.54.1.0
type: tool
title: "xerial sqlite-jdbc 3.54.1.0"
summary: "xerial sqlite-jdbc 3.54.1.0: a JDBC driver that is mostly native code, bundling patched SQLite 3.54.1 as JNI libraries for 23 platforms."
aliases: ["sqlite-jdbc", "xerial sqlite-jdbc 3.54.1.0", "\"org.xerial:sqlite-jdbc\""]
status: current
observed_on: 2026-11-28
sources:
  - id: source/public-review-junit-sqlite-jdbc
    retrieved: 2026-11-28T17:08:57Z
    snapshot_sha256: "2760a20f96d2b2f15f7827aad1da3fef08de2835ad82f13ce24b0370f61c3748"
    path: "../../../../../sources/public-review-junit-sqlite-jdbc.md"
    read_on: 2026-11-28
links: [tool/maven/org.junit.platform/junit-platform-console-standalone/6.1.3]
unknowns: [audit.install_scripts]
schema: 1
ecosystem: maven
name: "org.xerial/sqlite-jdbc"
version: "3.54.1.0"
integrity: sha256:f8dce420a6016278497f4f0560f65602b9db858de141b541cf91a4644ebe4639
audited: 2026-11-28
audit:
  install_scripts: null
  capabilities: [native-code, file-write, process-spawn]
  source: repo1.maven.org
  source_read: true
reviewed: 2026-11-28
reviewer: review-agent
verdict: pass-with-conditions
evidence: "Central checksums recomputed and equal. PGP signature valid against key C1CBA75EC9BD0BAF8061935459E05CE618187ED4, cross-checked only through a third party's verification metadata (no project key file), with a BADSIG negative control. The jar has no build attestation. Its Linux libraries equal the git blobs at the tag and the native-build run outputs, and report SQLite 3.54.1. Source read at the tag. Nothing was executed."
notes: "About 1.1 MB of native C per platform runs inside the JVM: SQLite 3.54.1 patched at build time to register 19 extra SQL functions on every connection. Extension loading is compiled in and off by default. GHSA-6phf-6h5g-97j2 (CVE-2023-32697, remote code execution through an attacker-controlled JDBC URL) is fixed in 3.41.2.2 and does not affect this version."
risks: []
conditions:
  - "Pinned by SHA-256 under its original file name (the automatic module name derives from it), plus the pre-extracted, hash-checked Linux library of each platform: aarch64 2deb508458a39049204b0e92db5d82e53598eb4e2d34dff3ee29cc47a38f83ee and x86_64 9149f234a03da04caba72ce534dfa0f0e5b999ae8d03d630034be65f24c7b44c."
  - "The jar is on the module path with native access granted to its own module only, never to all unnamed modules."
  - "Loading is from the pinned library path. Extraction uses a temp directory on a no-exec filesystem, so a failed pinned load fails closed and the default extraction and its subprocess probe are not reached."
  - "JDBC URLs are built by fixed code (a file under a per-run directory or in memory). Resource URLs, extension loading, the driver's backup and restore statements, ATTACH and VACUUM INTO are not used."
  - "SQL is limited to a reviewed allow-list; full-text, R-Tree, dbstat and session features and the 19 extra functions are not called."
  - "Linux glibc aarch64 and x86_64 only, in tests, with no secrets. Expiry 2027-05-28 or earlier on any re-review trigger."
advisories: []
lifecycle: active
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-10"
provenance:
  - change: "2026-12-10"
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

| Field | Value |
|---|---|
| Verdict | pass with conditions |
| SQLite | 3.54.1 |
| License | Apache-2.0 |

## tool/npm/biomejs/biome/2.6.9

---
id: tool/npm/biomejs/biome/2.6.9
type: tool
title: "@biomejs/biome 2.6.9 (launcher and schemas)"
summary: "Biome 2.6.9 launcher package (linter and formatter, Rust): reviewed as a dev-only tool; it selects one of ten optional platform packages."
aliases: ["biome", "biome 2.6.9", "@biomejs/biome"]
status: current
observed_on: 2026-11-28
sources:
  - id: source/public-review-biome-2-6-9
    retrieved: 2026-11-28T17:08:57Z
    snapshot_sha256: "ca9c544c4e8e22db5c760f6ad858ba6fb07a3d1de5f2b8e814a1c48ad95bbc8b"
    path: "../../../../../sources/public-review-biome-2-6-9.md"
    read_on: 2026-11-28
links: [tool/npm/biomejs/cli-linux-x64/2.6.9, tool/npm/biomejs/cli-linux-arm64/2.6.9]
unknowns: []
schema: 1
ecosystem: npm
name: "@biomejs/biome"
version: "2.6.9"
integrity: sha512-RelCBDzTXu4DBU8c35P4iMrDO80SUjW0OgjDA7CT1z3UcCU5IclWTZ2XnMelI4frQL//xg2K2BQxAhcOKxdPQA==
audited: 2026-11-27
audit:
  install_scripts: 0
  capabilities: [process-spawn, env-override]
  source: registry.npmjs.org
  source_read: true
reviewed: 2026-11-27
reviewer: review-agent
verdict: pass-with-conditions
evidence: "Tarball sha512, sha1 and sha256 recomputed and equal to the registry values. Both npm registry signatures verified, with a negative control. SLSA v1 provenance verified and tied to the maintainers' release workflow run 45415715433 at commit cfef4254 (tag @biomejs/biome@2.6.9). The 108-line launcher was read in full. No install scripts. Source grepped at the release commit; binaries inspected statically, not rebuilt or run."
notes: "Published 2026-11-24, three days before the review. The GitHub release is not immutable, so the registry integrity is the pin. Nothing was installed or executed during the review."
risks: []
conditions:
  - "Adoption at least seven days after publication (2026-11-24T15:14Z), after a check that the version is not deprecated, that no newer patch carries a security fix and that advisory databases are still empty."
  - "Exact version pin with a committed lockfile whose integrity values equal the reviewed ones. Install scripts are disabled and registry signatures are audited after installation."
  - "The platform executable is called by its path. The package launcher is avoided because it honours an override variable, runs ldd through a shell and resolves modules from parent directories."
  - "Only the ci, lint and format commands are used, without write, fix or suppress flags and always with an explicit configuration path. The upgrade, migrate, daemon and language-server commands and git-based file selection are outside the review."
  - "The configuration sets root true, lists no plugins (a JavaScript plugin runs code in an embedded engine), extends no package and is under change control. Symlinks pointing outside the tree are absent."
  - "Cache and config home variables point to empty job-local directories. BIOME_BINARY, BIOME_CONFIG_PATH, BIOME_LOG_* and NODE_PATH are unset, and the job holds no secrets."
  - "Linux glibc x64 and arm64 only, as a dev-only tool never loaded by application code. The other eight platform packages, musl builds, macOS and Windows were not reviewed."
  - "A version change, including a patch release, needs a new review."
advisories: []
lifecycle: active
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-10"
provenance:
  - change: "2026-12-10"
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
| Verdict | pass with conditions |
| Pin | sha512 integrity above |
| Install scripts | none |
| Platform packages | ten optional; two reviewed (see links) |

## tool/npm/biomejs/cli-linux-arm64/2.6.9

---
id: tool/npm/biomejs/cli-linux-arm64/2.6.9
type: tool
title: "@biomejs/cli-linux-arm64 2.6.9 (Biome executable)"
summary: "Biome 2.6.9 native executable for Linux arm64 glibc: a 92 to 100 MB stripped Rust binary, reviewed as a dev-only tool."
aliases: ["cli-linux-arm64", "biome linux-arm64"]
status: current
observed_on: 2026-11-28
sources:
  - id: source/public-review-biome-2-6-9
    retrieved: 2026-11-28T17:08:57Z
    snapshot_sha256: "ca9c544c4e8e22db5c760f6ad858ba6fb07a3d1de5f2b8e814a1c48ad95bbc8b"
    path: "../../../../../sources/public-review-biome-2-6-9.md"
    read_on: 2026-11-28
links: [tool/npm/biomejs/biome/2.6.9]
unknowns: []
schema: 1
ecosystem: npm
name: "@biomejs/cli-linux-arm64"
version: "2.6.9"
integrity: sha512-x73OpQSuQLuvNfzXWEjf0mK95NxlJQX4eG/jmuSrGWOz+/jcLUE4N/21yBu3n0X+wa8bJ3NsWNvmNacLnyc2CQ==
audited: 2026-11-27
audit:
  install_scripts: 0
  capabilities: [native-code, network, process-spawn, js-plugins]
  source: registry.npmjs.org
  source_read: true
reviewed: 2026-11-27
reviewer: review-agent
verdict: pass-with-conditions
evidence: "Tarball hashes recomputed and equal to the registry; both registry signatures and the SLSA v1 provenance verified, tied to release workflow run 45415715433 at commit cfef4254. The binary equals the GitHub release asset and its GitHub artifact attestation. Dynamic imports and strings were read with file, strings and nm; linked crates match the lockfile at the tag. Source grepped; the binary was not rebuilt or run."
notes: "Intended for an isolated arm64 environment with no network. Published 2026-11-24. Tarball 34,027,322 bytes, 92,147,595 bytes unpacked; the crate list equals the x64 one apart from rand_core 0.6.4."
risks:
  - id: linked-crate-rand
    advisory: GHSA-cq8v-f236-94qc
    note: "Linked rand 0.8.5 is unsound only with a custom log logger together with thread_rng; not reachable from input files."
  - id: linked-crate-chrono
    advisory: RUSTSEC-2026-0543
    note: "Linked chrono 0.4.45 is flagged unmaintained; informational, not a vulnerability."
conditions:
  - "The HTTP client is reached only by the upgrade command, which refuses npm installs. Process spawning (git, node, brew) is reached only by commands outside the reviewed set."
  - "A JavaScript plugin listed in the configuration would run in an embedded engine; the reviewed configuration lists none."
  - "Used on Linux glibc arm64 only, called by its path, in jobs without secrets."
advisories: [GHSA-cq8v-f236-94qc, RUSTSEC-2026-0543]
lifecycle: active
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-10"
provenance:
  - change: "2026-12-10"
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

| Field | Value |
|---|---|
| Verdict | pass with conditions |
| Platform | Linux arm64 glibc |
| Install scripts | none |

## tool/npm/biomejs/cli-linux-x64/2.6.9

---
id: tool/npm/biomejs/cli-linux-x64/2.6.9
type: tool
title: "@biomejs/cli-linux-x64 2.6.9 (Biome executable)"
summary: "Biome 2.6.9 native executable for Linux x64 glibc: a 92 to 100 MB stripped Rust binary, reviewed as a dev-only tool."
aliases: ["cli-linux-x64", "biome linux-x64"]
status: current
observed_on: 2026-11-28
sources:
  - id: source/public-review-biome-2-6-9
    retrieved: 2026-11-28T17:08:57Z
    snapshot_sha256: "ca9c544c4e8e22db5c760f6ad858ba6fb07a3d1de5f2b8e814a1c48ad95bbc8b"
    path: "../../../../../sources/public-review-biome-2-6-9.md"
    read_on: 2026-11-28
links: [tool/npm/biomejs/biome/2.6.9]
unknowns: []
schema: 1
ecosystem: npm
name: "@biomejs/cli-linux-x64"
version: "2.6.9"
integrity: sha512-uVrqS0HDjRzFlx88ZpfmlZvJ+xIwTU+110vunzrYvZQ5OqXl/1ugMTNvAs61hejH7jh7iequKJwagRVarrYcSQ==
audited: 2026-11-27
audit:
  install_scripts: 0
  capabilities: [native-code, network, process-spawn, js-plugins]
  source: registry.npmjs.org
  source_read: true
reviewed: 2026-11-27
reviewer: review-agent
verdict: pass-with-conditions
evidence: "Tarball hashes recomputed and equal to the registry; both registry signatures and the SLSA v1 provenance verified, tied to release workflow run 45415715433 at commit cfef4254. The binary equals the GitHub release asset and its GitHub artifact attestation. Dynamic imports and strings were read with file, strings and nm; linked crates match the lockfile at the tag. Source grepped; the binary was not rebuilt or run."
notes: "Intended for CI runners. Published 2026-11-24. Tarball 35,536,247 bytes, 100,223,469 bytes unpacked."
risks:
  - id: linked-crate-rand
    advisory: GHSA-cq8v-f236-94qc
    note: "Linked rand 0.8.5 is unsound only with a custom log logger together with thread_rng; not reachable from input files."
  - id: linked-crate-chrono
    advisory: RUSTSEC-2026-0543
    note: "Linked chrono 0.4.45 is flagged unmaintained; informational, not a vulnerability."
conditions:
  - "The HTTP client is reached only by the upgrade command, which refuses npm installs. Process spawning (git, node, brew) is reached only by commands outside the reviewed set."
  - "A JavaScript plugin listed in the configuration would run in an embedded engine; the reviewed configuration lists none."
  - "Used on Linux glibc x64 only, called by its path, in jobs without secrets."
advisories: [GHSA-cq8v-f236-94qc, RUSTSEC-2026-0543]
lifecycle: active
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-10"
provenance:
  - change: "2026-12-10"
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

| Field | Value |
|---|---|
| Verdict | pass with conditions |
| Platform | Linux x64 glibc |
| Install scripts | none |

## tool/nuget/microsoft.data.sqlite/10.0.15

---
id: tool/nuget/microsoft.data.sqlite/10.0.15
type: tool
title: "Microsoft.Data.Sqlite 10.0.15"
summary: "Microsoft.Data.Sqlite 10.0.15: the ADO.NET SQLite provider. As published it resolves SQLitePCLRaw 2.1.13 (SQLite 3.53.3); reviewed only with SQLitePCLRaw 2.1.14 pinned."
aliases: ["microsoft.data.sqlite"]
status: current
observed_on: 2026-11-28
sources:
  - id: source/public-review-nuget-mstest-sqlite
    retrieved: 2026-11-28T17:08:57Z
    snapshot_sha256: "6f011f4d5626cb60ab589d0520b3881a1ee6529cdba4cc7cf7da0f80ea5645a1"
    path: "../../../../sources/public-review-nuget-mstest-sqlite.md"
    read_on: 2026-11-28
links: [tool/nuget/sqlitepclraw.bundle_e_sqlite3/2.1.14]
unknowns: [audit.install_scripts]
schema: 1
ecosystem: nuget
name: "Microsoft.Data.Sqlite"
version: "10.0.15"
integrity: sha512-Tj+zwGHKyBat4qQktUjL/sNgFbNjNad3aAr9BOMSUUxbVfx/Dh7HpzjcoCc0PxoLfXn8l6vxFa5TJrKnD7hB4A==
audited: 2026-11-28
audit:
  install_scripts: null
  capabilities: [native-code, file-write]
  source: api.nuget.org
  source_read: false
reviewed: 2026-11-28
reviewer: review-agent
verdict: pass-with-conditions
evidence: "SHA-512 and size recomputed and equal to the registry catalog; author (Microsoft) and repository signatures verified, with a negative control. Its dependency range requires SQLitePCLRaw 2.1.13 or later, so NuGet resolves 2.1.13, whose native library reports SQLite 3.53.3 in its source id. No advisory database flags 2.1.13."
notes: "The verdict applies only with SQLitePCLRaw.bundle_e_sqlite3 2.1.14 pinned as a direct reference (six-package locked closure, SQLite 3.54.0). The default resolution is rejected; the ten risks are CVEs in SQLite 3.53.3, fixed in 3.54.0."
risks:
  - id: cve-2026-119371
    advisory: CVE-2026-119371
    note: "Stack exhaustion or limits bypass."
  - id: cve-2026-119372
    advisory: CVE-2026-119372
    note: "FTS3 use-after-free."
  - id: cve-2026-119373
    advisory: CVE-2026-119373
    note: "FTS5 heap overflow."
  - id: cve-2026-119374
    advisory: CVE-2026-119374
    note: "FTS5 heap overflow."
  - id: cve-2026-119375
    advisory: CVE-2026-119375
    note: "WAL uninitialised memory read."
  - id: cve-2026-119376
    advisory: CVE-2026-119376
    note: "Stack exhaustion or limits bypass."
  - id: cve-2026-119377
    advisory: CVE-2026-119377
    note: "Authorizer bypass."
  - id: cve-2026-119378
    advisory: CVE-2026-119378
    note: "R-Tree use-after-free."
  - id: cve-2026-119379
    advisory: CVE-2026-119379
    note: "Session changeset_apply heap overflow."
  - id: cve-2026-119591
    advisory: CVE-2026-119591
    note: "Stack exhaustion or limits bypass."
conditions:
  - "Direct references: this package and SQLitePCLRaw.bundle_e_sqlite3 2.1.14; any SQLitePCLRaw 2.1.13 in the lock file fails a gate."
  - "The lock file lists exactly the six reviewed packages with the reviewed content hashes, restored from a local feed with signature validation required. The native library is checked against its reviewed SHA-256 before any run."
  - "Extension loading is not used. Databases live in memory or a per-run directory. Tests only."
  - "Re-review on a version change, a new package in the lock file, or a SQLite CVE not fixed in 3.54.0."
advisories: [CVE-2026-119371, CVE-2026-119372, CVE-2026-119373, CVE-2026-119374, CVE-2026-119375, CVE-2026-119376, CVE-2026-119377, CVE-2026-119378, CVE-2026-119379, CVE-2026-119591]
lifecycle: active
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-10"
provenance:
  - change: "2026-12-10"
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
| Verdict | pass with conditions |
| Default closure | rejected (SQLite 3.53.3) |
| License | MIT |

## tool/nuget/mstest.testadapter/4.5.3

---
id: tool/nuget/mstest.testadapter/4.5.3
type: tool
title: "MSTest.TestAdapter 4.5.3"
summary: "MSTest.TestAdapter 4.5.3: the MSTest engine and its Microsoft.Testing.Platform hook, the package that brings in the test platform and its telemetry client."
aliases: ["mstest testadapter", "mstest adapter 4.5.3"]
status: current
observed_on: 2026-11-28
sources:
  - id: source/public-review-nuget-mstest-sqlite
    retrieved: 2026-11-28T17:08:57Z
    snapshot_sha256: "6f011f4d5626cb60ab589d0520b3881a1ee6529cdba4cc7cf7da0f80ea5645a1"
    path: "../../../../sources/public-review-nuget-mstest-sqlite.md"
    read_on: 2026-11-28
links: [tool/nuget/mstest.testframework/4.5.3]
unknowns: [audit.install_scripts]
schema: 1
ecosystem: nuget
name: "MSTest.TestAdapter"
version: "4.5.3"
integrity: sha512-v22AvGCgWvyveK2/xU3he/rxGAxrhvxIR72z0ovXJ9ryZkYEuMCcUCODL9CdGKm7dTKmH4AB+j7uH8V500PUew==
audited: 2026-11-28
audit:
  install_scripts: null
  capabilities: [build-time-code, network, telemetry]
  source: api.nuget.org
  source_read: true
reviewed: 2026-11-28
reviewer: review-agent
verdict: pass-with-conditions
evidence: "SHA-512 and size recomputed and equal to the registry catalog. Author (Microsoft) and repository signatures verified, with signed content hash recomputed and a negative control. Its two MSBuild tasks (entry point, config file) and Roslyn analyzers are Microsoft-signed build-time code. Telemetry and exit-code behaviour read in microsoft/testfx at commit 0b1d8b5f. Nothing restored or run."
notes: "Telemetry is on by default and sends hashed data to a Microsoft Application Insights endpoint unless opted out by exact value 1 or true. A hand-written entry point with telemetry disabled in code was suggested as defence in depth."
risks: []
conditions:
  - "Exactly two direct references, MSTest.TestFramework and MSTest.TestAdapter at 4.5.3; no MSTest meta package, MSTest.Sdk, Microsoft.NET.Test.Sdk or other test-platform extension."
  - "Restore is locked to a committed lock file listing the nine reviewed packages with the reviewed content hashes, from a local feed that holds only those files. Signature validation is required and trusts the repository signer and the Microsoft author certificate."
  - "The test application is built as an executable and run directly with a fixed command line that sets a minimum expected test count. The dotnet test command and VSTest mode are not used."
  - "Telemetry is opted out with the variables TESTINGPLATFORM_TELEMETRY_OPTOUT and DOTNET_CLI_TELEMETRY_OPTOUT set to exactly 1 or true. The run starts from an empty environment; no other TESTINGPLATFORM_* variable is set."
  - "The ignore-exit-code option and variable turn a failing run green, and testconfig.json can supply option defaults. Both, the server and pipe options, dynamic extensions and run-settings files are forbidden by a build gate."
  - "Re-review on any version change, a new package in the lock file, pruning turning off, an SDK change or a new advisory in the closure."
advisories: []
lifecycle: active
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-10"
provenance:
  - change: "2026-12-10"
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

| Field | Value |
|---|---|
| Verdict | pass with conditions |
| Telemetry | on by default; opt-out by environment value |
| License | MIT |

## tool/nuget/mstest.testframework/4.5.3

---
id: tool/nuget/mstest.testframework/4.5.3
type: tool
title: "MSTest.TestFramework 4.5.3"
summary: "MSTest.TestFramework 4.5.3: the MSTest attributes and Assert API, a Microsoft package reviewed together with MSTest.TestAdapter."
aliases: ["mstest testframework", "mstest 4.5.3"]
status: current
observed_on: 2026-11-28
sources:
  - id: source/public-review-nuget-mstest-sqlite
    retrieved: 2026-11-28T17:08:57Z
    snapshot_sha256: "6f011f4d5626cb60ab589d0520b3881a1ee6529cdba4cc7cf7da0f80ea5645a1"
    path: "../../../../sources/public-review-nuget-mstest-sqlite.md"
    read_on: 2026-11-28
links: [tool/nuget/mstest.testadapter/4.5.3]
unknowns: [audit.install_scripts]
schema: 1
ecosystem: nuget
name: "MSTest.TestFramework"
version: "4.5.3"
integrity: sha512-eHQl2FJgnqZp8ZZ0301uiK5skd50Wpa2+VynaM2abmh717BdNoiJhJYS85WbocDZ3Z+h81H7vQPNjCVxreWH/Q==
audited: 2026-11-28
audit:
  install_scripts: null
  capabilities: [build-time-code]
  source: api.nuget.org
  source_read: true
reviewed: 2026-11-28
reviewer: review-agent
verdict: pass-with-conditions
evidence: "SHA-512 and size recomputed and equal to the registry catalog. Author (Microsoft) and nuget.org repository signatures parsed and verified; the signed content hash was recomputed with a negative control. Targets and props scanned for Exec, inline tasks and downloads; none. Behaviour read in the microsoft/testfx source at commit 0b1d8b5f. Nothing was restored or run."
notes: "Published 2026-11-11. The closure is 14 package ids in the nuspecs and 9 after the SDK's default package pruning for net10.0; all are Microsoft packages. Pruning was inferred from SDK properties, not observed in a restore."
risks: []
conditions:
  - "Exactly two direct references, MSTest.TestFramework and MSTest.TestAdapter at 4.5.3; no MSTest meta package, MSTest.Sdk, Microsoft.NET.Test.Sdk or other test-platform extension."
  - "Restore is locked to a committed lock file listing the nine reviewed packages with the reviewed content hashes, from a local feed that holds only those files. Signature validation is required and trusts the repository signer and the Microsoft author certificate."
  - "The test application is built as an executable and run directly with a fixed command line that sets a minimum expected test count. The dotnet test command and VSTest mode are not used."
  - "Telemetry is opted out with the variables TESTINGPLATFORM_TELEMETRY_OPTOUT and DOTNET_CLI_TELEMETRY_OPTOUT set to exactly 1 or true. The run starts from an empty environment; no other TESTINGPLATFORM_* variable is set."
  - "The ignore-exit-code option and variable turn a failing run green, and testconfig.json can supply option defaults. Both, the server and pipe options, dynamic extensions and run-settings files are forbidden by a build gate."
  - "Re-review on any version change, a new package in the lock file, pruning turning off, an SDK change or a new advisory in the closure."
advisories: []
lifecycle: active
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-10"
provenance:
  - change: "2026-12-10"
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

| Field | Value |
|---|---|
| Verdict | pass with conditions |
| Closure | 9 packages after pruning |
| License | MIT |

## tool/nuget/sqlitepclraw.bundle_e_sqlite3/2.1.14

---
id: tool/nuget/sqlitepclraw.bundle_e_sqlite3/2.1.14
type: tool
title: "SQLitePCLRaw.bundle_e_sqlite3 2.1.14"
summary: "SQLitePCLRaw.bundle_e_sqlite3 2.1.14: the bundle with native SQLite 3.54.0. Pinned directly because 2.1.13 bundles SQLite 3.53.3, which ten CVEs affect."
aliases: ["sqlitepclraw bundle_e_sqlite3", "e_sqlite3 2.1.14"]
status: current
observed_on: 2026-11-28
sources:
  - id: source/public-review-nuget-mstest-sqlite
    retrieved: 2026-11-28T17:08:57Z
    snapshot_sha256: "6f011f4d5626cb60ab589d0520b3881a1ee6529cdba4cc7cf7da0f80ea5645a1"
    path: "../../../../sources/public-review-nuget-mstest-sqlite.md"
    read_on: 2026-11-28
links: [tool/nuget/microsoft.data.sqlite/10.0.15]
unknowns: [audit.install_scripts]
schema: 1
ecosystem: nuget
name: "SQLitePCLRaw.bundle_e_sqlite3"
version: "2.1.14"
integrity: sha512-j/g9F8XbcmnNbrllJ9wTj3+CP2PjwKWFASgtrO8ClSPT3qQrAAwbhjUhHef3s4i4L4baIrJH5EPfbn1sRx/KHg==
audited: 2026-11-28
audit:
  install_scripts: null
  capabilities: [native-code, extension-loading]
  source: api.nuget.org
  source_read: true
reviewed: 2026-11-28
reviewer: review-agent
verdict: pass-with-conditions
evidence: "SHA-512 and size recomputed and equal to the registry catalog. Repository signature only; there is no author signature. The Linux x64 and arm64 native libraries report SQLite 3.54.0 with a source id matching sqlite.org, and their SHA-256 values are 4dc77b4c5c49be108470ada98911a5db7af9be23e923fdc2d00e2b93f55d70ac and c51ff623bc85ef89f1c4cfb340cd76d256b47d4dbee00c13443a497b8c10e365. Read with file, strings and objdump only."
notes: "Published 2026-10-13. Native binaries come from a build repository with no public push since 2025-03-07, and no git tag exists for 2.1.13 or 2.1.14, so the binaries cannot be tied to public source or CI. GHSA-2m69-gcr7-jv3q covers 2.1.11 and earlier only."
risks: []
conditions:
  - "Used as a direct pin over Microsoft.Data.Sqlite 10.0.15, in a six-package locked closure with the reviewed content hashes and the platform native library checked by SHA-256 after build."
  - "Signature policy trusts the repository signer for the package owners ericsink and SQLitePCLRaw; no author signature exists to verify."
  - "SQLite extension loading is compiled in and off unless code enables it; no code enables it. Use is limited to tests in an isolated environment with no secrets."
  - "A later 2.1.x release, a move to 3.x, or a SQLite CVE not fixed in 3.54.0 needs a new review."
advisories: []
lifecycle: active
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-10"
provenance:
  - change: "2026-12-10"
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

| Field | Value |
|---|---|
| Verdict | pass with conditions |
| SQLite | 3.54.0 |
| Signature | repository only |
| Replaces | 2.1.13 default (SQLite 3.53.3) |

## tool/tarball/dotnet-sdk-linux-arm64/10.0.404

---
id: tool/tarball/dotnet-sdk-linux-arm64/10.0.404
type: tool
title: ".NET SDK 10.0.404 tarball, Linux arm64"
summary: "Microsoft .NET SDK 10.0.404 (runtime 10.0.15) official Linux arm64 tarball; reviewed for offline and CI builds with fixed commands."
aliases: ["dotnet sdk 10.0.404 arm64", "dotnet-sdk-10.0.404-linux-arm64.tar.gz"]
status: current
observed_on: 2026-11-28
sources:
  - id: source/public-review-dotnet-sdk-10-0-404
    retrieved: 2026-11-28T17:08:57Z
    snapshot_sha256: "e69bf53ccb4704c8595868075bd096d02c1d4042b434df729ae63075405ab09b"
    path: "../../../../sources/public-review-dotnet-sdk-10-0-404.md"
    read_on: 2026-11-28
links: [tool/tarball/dotnet-sdk-linux-x64/10.0.404]
unknowns: [audit.install_scripts]
schema: 1
ecosystem: tarball
name: "dotnet-sdk-linux-arm64"
version: "10.0.404"
integrity: sha256:dcc820a4277ab6bb3f648c609d86f2a7912ba9a3d166545e7b95dff419c12f0f
audited: 2026-11-28
audit:
  install_scripts: null
  capabilities: [network, process-spawn, telemetry, build-time-code]
  source: builds.dotnet.microsoft.com
  source_read: true
reviewed: 2026-11-28
reviewer: review-agent
verdict: pass-with-conditions
evidence: "SHA-256 and SHA-512 of the 235,410,674 bytes recomputed; the SHA-512 equals the vendor release metadata, its GitHub copy and the vendor checksum file. The tar listing has 5,631 regular files and directories, no links, setuid bits or absolute paths. Authenticode of sdk/10.0.404/dotnet.dll verified, with a negative control. SDK behaviour read in dotnet/sdk at tag v10.0.404. Nothing was extracted or run."
notes: "10.0.404 is the patched version for GHSA-q7j6-px74-p2vw (dotnet-watch privilege escalation, affects 10.0.300 to 10.0.303 and 10.0.400 to 10.0.403). No detached signature exists for the binary tarball, and the native ELF files are unsigned, so their integrity rests on the hash alone. Built for Linux arm64."
risks: []
conditions:
  - "Only the two reviewed tarballs from the vendor download host are used, each checked against its pinned SHA-512 before extraction. A mismatch is a new review, never a hash update."
  - "Extracted into a fresh directory without preserving owner and called by absolute path; global.json fixes the SDK version with roll-forward disabled. No installer script, package manager or setup action is used."
  - "Every dotnet process runs with telemetry opt-out, no first-run certificate, workload update notifications disabled with the value true (the value 1 is not parsed) and build servers and node reuse off."
  - "Home, NuGet package folder, HTTP cache and temp directory are fresh and empty for each run, so nothing persists between runs."
  - "Build commands are fixed; the tool, dnx, workload, watch, dev-certs, new, publish and pack commands and file-based apps with package directives are not used."
  - "Project files count as code: a build-file allow-list applies, and restore sources are limited to a local folder with package audit off."
  - "The control is the sandbox that already holds the test code: no network, no credentials, read-only checkout. The SDK is not used on developer workstations."
  - "Re-review on any SDK or runtime version change, patch releases included, or a new advisory not fixed in 10.0.404."
advisories: []
lifecycle: active
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-10"
provenance:
  - change: "2026-12-10"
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
| Verdict | pass with conditions |
| Pin | SHA-256 above; SHA-512 matches vendor metadata |
| Support | LTS, end of life 2028-11-14 |

## tool/tarball/dotnet-sdk-linux-x64/10.0.404

---
id: tool/tarball/dotnet-sdk-linux-x64/10.0.404
type: tool
title: ".NET SDK 10.0.404 tarball, Linux x64"
summary: "Microsoft .NET SDK 10.0.404 (runtime 10.0.15) official Linux x64 tarball; reviewed for offline and CI builds with fixed commands."
aliases: ["dotnet sdk 10.0.404 x64", "dotnet-sdk-10.0.404-linux-x64.tar.gz"]
status: current
observed_on: 2026-11-28
sources:
  - id: source/public-review-dotnet-sdk-10-0-404
    retrieved: 2026-11-28T17:08:57Z
    snapshot_sha256: "e69bf53ccb4704c8595868075bd096d02c1d4042b434df729ae63075405ab09b"
    path: "../../../../sources/public-review-dotnet-sdk-10-0-404.md"
    read_on: 2026-11-28
links: [tool/tarball/dotnet-sdk-linux-arm64/10.0.404]
unknowns: [audit.install_scripts]
schema: 1
ecosystem: tarball
name: "dotnet-sdk-linux-x64"
version: "10.0.404"
integrity: sha256:c0610757a818fde4b960d27a0ac421f273068a05dc5ec7abafc01dbf84e9cb4d
audited: 2026-11-28
audit:
  install_scripts: null
  capabilities: [network, process-spawn, telemetry, build-time-code]
  source: builds.dotnet.microsoft.com
  source_read: true
reviewed: 2026-11-28
reviewer: review-agent
verdict: pass-with-conditions
evidence: "SHA-256 and SHA-512 of the 243,138,887 bytes recomputed; the SHA-512 equals the vendor release metadata, its GitHub copy and the vendor checksum file. The tar listing has 5,631 regular files and directories, no links, setuid bits or absolute paths. Authenticode of sdk/10.0.404/dotnet.dll verified, with a negative control. SDK behaviour read in dotnet/sdk at tag v10.0.404. Nothing was extracted or run."
notes: "10.0.404 is the patched version for GHSA-q7j6-px74-p2vw (dotnet-watch privilege escalation, affects 10.0.300 to 10.0.303 and 10.0.400 to 10.0.403). No detached signature exists for the binary tarball, and the native ELF files are unsigned, so their integrity rests on the hash alone. Built for Linux x64."
risks: []
conditions:
  - "Only the two reviewed tarballs from the vendor download host are used, each checked against its pinned SHA-512 before extraction. A mismatch is a new review, never a hash update."
  - "Extracted into a fresh directory without preserving owner and called by absolute path; global.json fixes the SDK version with roll-forward disabled. No installer script, package manager or setup action is used."
  - "Every dotnet process runs with telemetry opt-out, no first-run certificate, workload update notifications disabled with the value true (the value 1 is not parsed) and build servers and node reuse off."
  - "Home, NuGet package folder, HTTP cache and temp directory are fresh and empty for each run, so nothing persists between runs."
  - "Build commands are fixed; the tool, dnx, workload, watch, dev-certs, new, publish and pack commands and file-based apps with package directives are not used."
  - "Project files count as code: a build-file allow-list applies, and restore sources are limited to a local folder with package audit off."
  - "The control is the sandbox that already holds the test code: no network, no credentials, read-only checkout. The SDK is not used on developer workstations."
  - "Re-review on any SDK or runtime version change, patch releases included, or a new advisory not fixed in 10.0.404."
advisories: []
lifecycle: active
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-10"
provenance:
  - change: "2026-12-10"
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
| Verdict | pass with conditions |
| Pin | SHA-256 above; SHA-512 matches vendor metadata |
| Support | LTS, end of life 2028-11-14 |

## tool/tarball/temurin-jdk-linux-aarch64/25.0.5.1_2

---
id: tool/tarball/temurin-jdk-linux-aarch64/25.0.5.1_2
type: tool
title: "Eclipse Temurin JDK 25.0.5.1+2 tarball, Linux aarch64"
summary: "Eclipse Temurin JDK 25.0.5.1+2 (HotSpot) official Linux aarch64 tarball, the build that fixes the ten CVEs of the 2026-11-17 OpenJDK advisory."
aliases: ["temurin 25.0.5.1+2 aarch64", "jdk-25.0.5.1+2", "OpenJDK25U-jdk_aarch64_linux_hotspot_25.0.5.1_2.tar.gz"]
status: current
observed_on: 2026-11-28
sources:
  - id: source/public-review-java-toolchain
    retrieved: 2026-11-28T17:08:57Z
    snapshot_sha256: "41f43646a26cab88f4d2af8157ab113049d2404d678d253a78cf723579a5693d"
    path: "../../../../sources/public-review-java-toolchain.md"
    read_on: 2026-11-28
links: [tool/tarball/temurin-jdk-linux-x64/25.0.5.1_2]
unknowns: [audit.install_scripts]
schema: 1
ecosystem: tarball
name: "temurin-jdk-linux-aarch64"
version: "25.0.5.1+2"
integrity: sha256:c37879e0d08eeb1baa69fcbb7758cd455b7b1c0ceab1e2a136ccb1713c530984
audited: 2026-11-28
audit:
  install_scripts: null
  capabilities: [network, process-spawn, native-code]
  source: github.com
  source_read: false
reviewed: 2026-11-28
reviewer: review-agent
verdict: pass-with-conditions
evidence: "SHA-256 of the 140,197,557 bytes recomputed and equal to the checksum file, the Adoptium API, the GitHub asset digest and the build JSON. GPG signature valid against the publisher's primary key in a fresh keyring, with a BADSIG negative control. The archive has one top-level directory, no absolute or .. entries and no setuid bits. The upstream delta of 21 commits was read; the fork was not diffed. Nothing was executed."
notes: "The version string is 25.0.5.1+2; the id and version field use an underscore because the id segment cannot hold a plus sign. 25.0.5+8 is affected by CVE-2026-114938 to CVE-2026-114947 and was rejected; CVE-2026-114938 is an x64 memory-corruption issue fixed in this build. The GitHub release is not immutable, so the hash is the pin. SLSA provenance and an SBOM were not found."
risks: []
conditions:
  - "Only the two reviewed archives are used, each checked against its pinned SHA-256 (from the review, not only the downloaded checksum file) and its GPG signature from the primary key 3B04D753C9050D9A5D343F39843C48A565F8F04B before extraction. A mismatch is a new review."
  - "Extracted with the entry list checked first, into a fresh directory, then owned by root and read-only and never written (no certificate imports, no archive dumps into it)."
  - "Every JDK command runs with a scrubbed environment and is called by absolute path. JDK_JAVA_OPTIONS, JAVA_TOOL_OPTIONS, JDK_JAVAC_OPTIONS and CLASSPATH are never set; the runner's preinstalled JDKs are not used."
  - "Only javac, java and jar (plus javap and jdeps) are used. jshell, jwebserver, jdb, jcmd, jhsdb, jstatd, rmiregistry and jpackage are not."
  - "The verdict lapses when an archive's SHA-256 changes or when a Temurin 25 release fixes a vulnerability affecting this version. The next scheduled critical patch update is January 2027. Expiry 2027-05-28."
advisories: []
lifecycle: active
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-10"
provenance:
  - change: "2026-12-10"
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

| Field | Value |
|---|---|
| Verdict | pass with conditions |
| Asset | OpenJDK25U-jdk_aarch64_linux_hotspot_25.0.5.1_2.tar.gz |
| Version string | 25.0.5.1+2 |

## tool/tarball/temurin-jdk-linux-x64/25.0.5.1_2

---
id: tool/tarball/temurin-jdk-linux-x64/25.0.5.1_2
type: tool
title: "Eclipse Temurin JDK 25.0.5.1+2 tarball, Linux x64"
summary: "Eclipse Temurin JDK 25.0.5.1+2 (HotSpot) official Linux x64 tarball, the build that fixes the ten CVEs of the 2026-11-17 OpenJDK advisory."
aliases: ["temurin 25.0.5.1+2 x64", "jdk-25.0.5.1+2", "OpenJDK25U-jdk_x64_linux_hotspot_25.0.5.1_2.tar.gz"]
status: current
observed_on: 2026-11-28
sources:
  - id: source/public-review-java-toolchain
    retrieved: 2026-11-28T17:08:57Z
    snapshot_sha256: "41f43646a26cab88f4d2af8157ab113049d2404d678d253a78cf723579a5693d"
    path: "../../../../sources/public-review-java-toolchain.md"
    read_on: 2026-11-28
links: [tool/tarball/temurin-jdk-linux-aarch64/25.0.5.1_2]
unknowns: [audit.install_scripts]
schema: 1
ecosystem: tarball
name: "temurin-jdk-linux-x64"
version: "25.0.5.1+2"
integrity: sha256:760f91b22c3efc9bd1b64ff950598231be82928cc807e30691a0e7a2995a62c0
audited: 2026-11-28
audit:
  install_scripts: null
  capabilities: [network, process-spawn, native-code]
  source: github.com
  source_read: false
reviewed: 2026-11-28
reviewer: review-agent
verdict: pass-with-conditions
evidence: "SHA-256 of the 141,362,230 bytes recomputed and equal to the checksum file, the Adoptium API, the GitHub asset digest and the build JSON. GPG signature valid against the publisher's primary key in a fresh keyring, with a BADSIG negative control. The archive has one top-level directory, no absolute or .. entries and no setuid bits. The upstream delta of 21 commits was read; the fork was not diffed. Nothing was executed."
notes: "The version string is 25.0.5.1+2; the id and version field use an underscore because the id segment cannot hold a plus sign. 25.0.5+8 is affected by CVE-2026-114938 to CVE-2026-114947 and was rejected; CVE-2026-114938 is an x64 memory-corruption issue fixed in this build. The GitHub release is not immutable, so the hash is the pin. SLSA provenance and an SBOM were not found."
risks: []
conditions:
  - "Only the two reviewed archives are used, each checked against its pinned SHA-256 (from the review, not only the downloaded checksum file) and its GPG signature from the primary key 3B04D753C9050D9A5D343F39843C48A565F8F04B before extraction. A mismatch is a new review."
  - "Extracted with the entry list checked first, into a fresh directory, then owned by root and read-only and never written (no certificate imports, no archive dumps into it)."
  - "Every JDK command runs with a scrubbed environment and is called by absolute path. JDK_JAVA_OPTIONS, JAVA_TOOL_OPTIONS, JDK_JAVAC_OPTIONS and CLASSPATH are never set; the runner's preinstalled JDKs are not used."
  - "Only javac, java and jar (plus javap and jdeps) are used. jshell, jwebserver, jdb, jcmd, jhsdb, jstatd, rmiregistry and jpackage are not."
  - "The verdict lapses when an archive's SHA-256 changes or when a Temurin 25 release fixes a vulnerability affecting this version. The next scheduled critical patch update is January 2027. Expiry 2027-05-28."
advisories: []
lifecycle: active
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-10"
provenance:
  - change: "2026-12-10"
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

| Field | Value |
|---|---|
| Verdict | pass with conditions |
| Asset | OpenJDK25U-jdk_x64_linux_hotspot_25.0.5.1_2.tar.gz |
| Version string | 25.0.5.1+2 |
