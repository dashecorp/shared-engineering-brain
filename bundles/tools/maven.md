# Bundle: tools, ecosystem maven

Whole records of type tool in id order, 2 records from tool/maven/org.junit.platform/junit-platform-console-standalone/6.1.3 to tool/maven/org.xerial/sqlite-jdbc/3.54.1.0. Each record follows a heading that names its id, as its file reads in this release; a relative link in a record is relative to that file.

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
