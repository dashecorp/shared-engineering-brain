# Bundle: tools, ecosystem nuget

Whole records of type tool in id order, 4 records from tool/nuget/microsoft.data.sqlite/10.0.15 to tool/nuget/sqlitepclraw.bundle_e_sqlite3/2.1.14. Each record follows a heading that names its id, as its file reads in this release; a relative link in a record is relative to that file.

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
