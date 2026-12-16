# Bundle: tools, ecosystem tarball

Whole records of type tool in id order, 4 records from tool/tarball/dotnet-sdk-linux-arm64/10.0.404 to tool/tarball/temurin-jdk-linux-x64/25.0.5.1_2. Each record follows a heading that names its id, as its file reads in this release; a relative link in a record is relative to that file.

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
