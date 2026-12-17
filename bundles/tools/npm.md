# Bundle: tools, ecosystem npm

Whole records of type tool in id order, 12 records from tool/npm/axe-core/4.14.1 to tool/npm/xterm/xterm/6.0.0. Each record follows a heading that names its id, as its file reads in this release; a relative link in a record is relative to that file.

## tool/npm/axe-core/4.14.1

---
id: tool/npm/axe-core/4.14.1
type: tool
title: "axe-core 4.14.1 (accessibility rules engine)"
summary: "axe-core 4.14.1, the axe accessibility rules engine: one package, no dependencies, no install script; reviewed as a dev and test dependency only."
aliases: ["axe-core", "axe-core 4.14.1", "axe", "axe accessibility"]
status: current
observed_on: 2026-12-16
sources:
  - id: source/public-review-axe-core-4-14-1
    retrieved: 2026-12-16T00:14:37Z
    snapshot_sha256: "463f5060a743a9c7e27923ad2d652e7d1c3e3f7b3714e17ae2c5de92176e837b"
    path: "../../../../sources/public-review-axe-core-4-14-1.md"
    read_on: 2026-12-16
links: []
unknowns: []
schema: 1
ecosystem: npm
name: "axe-core"
version: "4.14.1"
integrity: sha512-FHfa+lmNjQZfJz1q8wKqIDwC6DExcHt/pkjNQb09a3NPjCKg2rhu5qb2S4r76ASyFNNtuFooJpZe37OgudVGtQ==
audited: 2026-12-01
audit:
  install_scripts: 0
  capabilities: [network, dynamic-code]
  source: registry.npmjs.org
  source_read: true
reviewed: 2026-12-01
reviewer: review-agent
verdict: pass-with-conditions
evidence: "Tarball sha512 and sha1 recomputed and equal to the registry; both registry signatures verified, with a negative control. SLSA provenance names the signed release commit c3f48c63 and the vendor's deploy workflow. The non-built files equal git at that commit; the built bundles match the maintainers' SRI record. axe.js was searched: one XHR, for a stylesheet the page links; six new Function sites fed by rule data; no telemetry or storage. Nothing was installed or run."
notes: "Published 2026-11-16 by trusted publishing; MPL-2.0, file-level copyleft. It needs a DOM: the harness that gives one (jsdom, Playwright, Puppeteer) and the @axe-core wrappers are not covered and need their own review. The bundled libraries are inlined, so npm audit cannot see them."
risks: []
conditions:
  - "Exact devDependency pin with a committed lockfile whose single new entry has the integrity above. Installed only by npm ci --ignore-scripts; never through npx, the CLI package, a dist-tag or a CDN."
  - "Tests and CI only, in jobs with no deploy credentials; application code never imports it and no deployed bundle contains it, which a check shows."
  - "Run only against pages the project serves, with no untrusted iframes; configuration, custom checks and locales come from committed files only, never from page content, the environment or a network response."
  - "The package is never modified or copied out of node_modules; its MPL header and third-party licence file stay with any copy."
  - "npm audit signatures passes in CI on every change to its lockfile entry. No vendor cloud services or reporters."
  - "A version change, a patch included, or a change of maintainers, publisher, dependencies or install scripts needs a new review."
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
| Verdict | pass with conditions |
| Pin | sha512 integrity above |
| Dependencies | none |
| Install scripts | none |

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

## tool/npm/mermaid-js/mermaid-cli/12.2.0

---
id: tool/npm/mermaid-js/mermaid-cli/12.2.0
type: tool
title: "@mermaid-js/mermaid-cli 12.2.0 (renders Mermaid to SVG)"
summary: "The Mermaid command-line renderer 12.2.0, driving a headless Chrome through Puppeteer; reviewed for a contained build-time render job with mermaid 12.3.0."
aliases: ["mermaid-cli", "mermaid-cli 12.2.0", "mmdc", "@mermaid-js/mermaid-cli"]
status: current
observed_on: 2026-12-16
sources:
  - id: source/public-review-mermaid-12-3-0
    retrieved: 2026-12-16T00:20:46Z
    snapshot_sha256: "96e954bb3ec55422b49c28ee6814fa7ef7d3c801dd6e5bccd9378bd6e533221d"
    path: "../../../../../sources/public-review-mermaid-12-3-0.md"
    read_on: 2026-12-16
links: [tool/npm/mermaid/12.3.0, tool/npm/puppeteer/25.19.0]
unknowns: []
schema: 1
ecosystem: npm
name: "@mermaid-js/mermaid-cli"
version: "12.2.0"
integrity: sha512-oPfUxf4ly4MEf2wIgJh7DvtCz5mQFn9KFqCOZv5k2Vo7AtCAXO3NULy3W3UpNHDrP05Lbld7Gn6XeUgUWVpA2g==
audited: 2026-12-10
audit:
  install_scripts: 0
  capabilities: [process-spawn]
  source: registry.npmjs.org
  source_read: true
reviewed: 2026-12-10
reviewer: review-agent
verdict: pass-with-conditions
evidence: "Published 2026-11-02 by GitHub Actions with provenance: workflow release-publish.yml at tag 12.2.0, commit 1423a0d7. The tarball was read and the render path of src/index.js read in full. With mermaid 12.3.0 and puppeteer 25.19.0 its closure has 202 packages, one with an install script (puppeteer); npm audit and OSV found 0 issues. The rest of the closure is contained, not read."
notes: "The review names the version and its provenance; the integrity is the registry's value, equal to the render lockfile resolved under the review. The npm registry's metadata of 12.2.0, read on 2026-12-15, lists a prepare script, which npm runs only for a git install, never for a registry tarball. That 12.2.0 works with mermaid 12.3.0 as an override (its range allows it) was not run."
risks: []
conditions:
  - "Used only in the contained build-time render job of the Mermaid review, with mermaid 12.3.0 as an override and puppeteer 25.19.0, pinned by a committed lockfile and installed by npm ci --ignore-scripts."
  - "The job has no permissions, checkout, secrets or environment; the code runs as nobody with no-new-privs, no network and read-only files, proven first; Chrome comes from the runner image."
  - "The Mermaid configuration is fixed (strict, no HTML labels, no icon packs) and every SVG passes an SVG gate before it is served as an image."
  - "Any pin change needs a new review."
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
| Verdict | pass with conditions, contained render job only |
| Pin | sha512 integrity above |
| Provenance | release-publish.yml, commit 1423a0d7 |

## tool/npm/mermaid/12.3.0

---
id: tool/npm/mermaid/12.3.0
type: tool
title: "mermaid 12.3.0 (diagrams, rendered at build time)"
summary: "Mermaid 12.3.0: reviewed for rendering diagrams to SVG at build time in a contained CI job; in a reader's browser it is not recommended."
aliases: ["mermaid", "mermaid 12.3.0", "mermaid.js"]
status: current
observed_on: 2026-12-16
sources:
  - id: source/public-review-mermaid-12-3-0
    retrieved: 2026-12-16T00:20:46Z
    snapshot_sha256: "96e954bb3ec55422b49c28ee6814fa7ef7d3c801dd6e5bccd9378bd6e533221d"
    path: "../../../../sources/public-review-mermaid-12-3-0.md"
    read_on: 2026-12-16
links: [tool/npm/mermaid-js/mermaid-cli/12.2.0, tool/npm/puppeteer/25.19.0, tool/github/quartz/5.1.0]
unknowns: []
schema: 1
ecosystem: npm
name: "mermaid"
version: "12.3.0"
integrity: sha512-4113TdXeLAsMruJ79OpFL5O8+LTFXhQqZ260rF3tgUmiNAtRm4Uume04I+65PRN6yZ69J4f8rVYWW8zRk65UYw==
audited: 2026-12-10
audit:
  install_scripts: 0
  capabilities: []
  source: registry.npmjs.org
  source_read: true
reviewed: 2026-12-10
reviewer: review-agent
verdict: pass-with-conditions
evidence: "Tarball sha512 equal to the registry; SLSA provenance names commit 2086904e of the release workflow. No install scripts. The minified bundle was searched and its render path read: no eval, new Function or network use; one style element per diagram. OSV and npm audit: 0 for mermaid and its 116-package closure. Nothing was installed or run."
notes: "Published 2026-11-03. Client-side use needs inline styles on every page and ships 5.5 MB with ELK (EPL-2.0); obsidian-flavored-markdown loads 11.4.0 from a CDN with securityLevel loose, a fail. Pre-releases come from a personal account without provenance."
risks:
  - id: bundled-dompurify-high
    advisory: GHSA-hrxw-jjj6-2g2j
    note: "Bundled DOMPurify 3.4.17, a SAFE_FOR_TEMPLATES bypass. Mermaid never sets that option and the sites have no template engine: not reachable."
  - id: bundled-dompurify-moderate
    advisory: GHSA-qm7q-q8h9-jg8q
    note: "Bundled DOMPurify 3.4.17, a SAFE_FOR_TEMPLATES bypass. Not reachable, as above."
conditions:
  - "Pinned with mermaid-cli 12.2.0 and puppeteer 25.19.0 (mermaid also an override) in a lockfile resolved 14 or more days back; npm ci --ignore-scripts only; npm audit signatures passes, and a critical or unlisted high advisory fails the run."
  - "Rendered only at build time, in a job with no permissions, checkout, secrets or environment, as nobody with no-new-privs, no network and read-only files, proven first; Chrome from the runner image."
  - "Fixed configuration: securityLevel strict, htmlLabels false, deterministicIds true, default limits, no icon packs; init directives, frontmatter config, image shapes and types off an allowlist are refused."
  - "Per-diagram and per-job timeouts. An SVG gate refuses scripts, foreignObject, iframes, images, links, event handlers and outside references; SVGs are served only as images; the page policy does not change."
  - "Any pin change, client-side use or a new renderer needs a new review."
advisories: [GHSA-hrxw-jjj6-2g2j, GHSA-qm7q-q8h9-jg8q]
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
| Verdict | pass with conditions, build-time SVG only |
| Pin | sha512 integrity above |
| Client-side | not recommended |

## tool/npm/node-pty/1.1.0

---
id: tool/npm/node-pty/1.1.0
type: tool
title: "Pseudo-terminal package node-pty 1.1.0 (Windows ConPTY)"
summary: "On Windows, the prebuilt add-ons of node-pty 1.1.0 are unsigned and were rejected; it passes only with a source build and a pipe-security fix."
aliases: ["node-pty", "node-pty 1.1.0", "conpty node"]
status: current
observed_on: 2026-12-16
sources:
  - id: source/public-review-xterm-node-pty
    retrieved: 2026-12-16T00:17:52Z
    snapshot_sha256: "bd9704d07d2e62510c07417aebdc2469c007d7f6f630207bffb37a45dbad561c"
    path: "../../../../sources/public-review-xterm-node-pty.md"
    read_on: 2026-12-16
links: [tool/npm/xterm/xterm/6.0.0]
unknowns: []
schema: 1
ecosystem: npm
name: "node-pty"
version: "1.1.0"
integrity: sha512-20JqtutY6JPXTUnL0ij1uad7Qe1baT46lyolh2sSENDd4sTzKZ4nmAFkeAARDKwmlLjPx6XKRlwRUxwjOy+lUg==
audited: 2026-12-10
audit:
  install_scripts: 2
  capabilities: [native-code, process-spawn]
  source: registry.npmjs.org
  source_read: true
reviewed: 2026-12-10
reviewer: review-agent
verdict: pass-with-conditions
evidence: "Tarball sha512 checked against the registry, and Authenticode on every Windows binary: the add-ons Node loads, winpty.dll and winpty-agent.exe are unsigned; only conpty.dll and OpenConsole.exe carry the vendor's signature. No provenance. Line-by-line review of the Windows path: no network use, net only for named-pipe IPC. The install scripts check a folder and copy the ConPTY pair. Nothing was installed or run."
notes: "The prebuilt Windows add-ons of this tarball were rejected (high: unsigned, no provenance), and the reviewed setup could not meet the conditions; the review recommends a small ConPTY helper with anonymous pipes instead. Medium: the ConPTY pipes get the default security descriptor and their relay serves any local client; Windows searches the command line again; the child inherits the whole environment."
risks: []
conditions:
  - "The prebuilt add-ons are not used: they are built offline from the reviewed source with a pinned toolchain and Node 24 headers, and a check shows Node loads the built ones."
  - "The ConPTY data pipes get a security descriptor of their own through a local patch or wrapper, so no other local process can open them."
  - "The program starts by its absolute path, with an explicit environment, never the server's own."
  - "Installed with scripts off from a committed lockfile with the integrity above; node-addon-api 7.1.1 is a header-only build dependency."
  - "Only the Windows ConPTY path was reviewed; the prebuilds' match to their source was not checked."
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
| Verdict | pass with conditions, unmet by the reviewed setup |
| Prebuilt Windows add-ons | rejected: unsigned, no provenance |
| Install scripts | install and postinstall |

## tool/npm/puppeteer/25.19.0

---
id: tool/npm/puppeteer/25.19.0
type: tool
title: "puppeteer 25.19.0 (headless Chrome driver)"
summary: "Puppeteer 25.19.0 as the browser driver of the Mermaid render job: its postinstall downloads a browser and never runs; Chrome comes from the runner image."
aliases: ["puppeteer", "puppeteer 25.19.0"]
status: current
observed_on: 2026-12-16
sources:
  - id: source/public-review-mermaid-12-3-0
    retrieved: 2026-12-16T00:20:46Z
    snapshot_sha256: "96e954bb3ec55422b49c28ee6814fa7ef7d3c801dd6e5bccd9378bd6e533221d"
    path: "../../../../sources/public-review-mermaid-12-3-0.md"
    read_on: 2026-12-16
links: [tool/npm/mermaid/12.3.0, tool/npm/mermaid-js/mermaid-cli/12.2.0]
unknowns: []
schema: 1
ecosystem: npm
name: "puppeteer"
version: "25.19.0"
integrity: sha512-38yJg6bAi6TOfQr/UTKllIVfm5zMWxBzURETCF3mzSylKQr9yUMyLz7YMl2yJCgfkJfhRl+j0qeKtm++X4J68w==
audited: 2026-12-10
audit:
  install_scripts: 1
  capabilities: [network, process-spawn]
  source: registry.npmjs.org
  source_read: false
reviewed: 2026-12-10
reviewer: review-agent
verdict: pass-with-conditions
evidence: "In the 202-package render closure, puppeteer is the one package with an install script: postinstall runs install.mjs, which downloads a browser. With scripts off it never runs, and Chrome is taken from the runner image through executablePath. npm audit and OSV found 0 issues in the closure. Its code was not read: containment is the control."
notes: "Published 2026-11-25. The integrity is the registry's value, equal to the render lockfile resolved under the review; the review names the version, not the hash. The runner's Chrome is not pinned by the site."
risks: []
conditions:
  - "Installed only by npm ci --ignore-scripts from the committed render lockfile, so no browser is downloaded; Chrome comes from the runner image, its version printed, and the job fails without it."
  - "Runs only in the contained render job: no permissions, checkout, secrets or environment, as nobody with no-new-privs, no network and read-only files, proven first; --no-sandbox only inside that."
  - "Any pin change, or a browser download, needs a new review."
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
| Verdict | pass with conditions, contained render job only |
| Pin | sha512 integrity above |
| Install script | postinstall, never run |

## tool/npm/typescript/6.0.3

---
id: tool/npm/typescript/6.0.3
type: tool
title: "typescript 6.0.3 (tsc and parser)"
summary: "TypeScript 6.0.3, the last JavaScript release: one package, no dependencies, no native code, reviewed for type checks and an in-process parser in CI."
aliases: ["typescript", "typescript 6.0.3", "tsc 6.0.3"]
status: current
observed_on: 2026-12-15
sources:
  - id: source/public-review-typescript
    retrieved: 2026-12-15T23:52:03Z
    snapshot_sha256: "4fa350ec5fa85261d2861a2b7c777af568daeb3099d705b452f10a7dbd101ac3"
    path: "../../../../sources/public-review-typescript.md"
    read_on: 2026-12-15
  - id: source/public-review-typescript-addendum-v6
    retrieved: 2026-12-15T23:52:03Z
    snapshot_sha256: "0ff32ed72f3ba9e3e3d8fae8966b49db8d49bfcbcfded7c5c052337162ff24b0"
    path: "../../../../sources/public-review-typescript-addendum-v6.md"
    read_on: 2026-12-15
links: []
unknowns: []
schema: 1
ecosystem: npm
name: "typescript"
version: "6.0.3"
integrity: sha512-y2TvuxSZPDyQakkFRPZHKFm+KKVqIisdg9/CZwm9ftvKXLP8NRWj38/ODjNbr43SsoXqNuAisEf1GdCxqWcdBw==
audited: 2026-11-26
audit:
  install_scripts: 0
  capabilities: [file-write, process-spawn, network]
  source: registry.npmjs.org
  source_read: true
reviewed: 2026-11-30
reviewer: review-agent
verdict: pass-with-conditions
evidence: "Tarball sha512 and sha1 recomputed and equal to the registry; registry signature verified. All 139 packaged files but package.json equal the git blobs of tag v6.0.3 (050880ce, the gitHead). The tsc and parser paths hold no child_process, net, http, eval or new Function; process and network use is only in tsserver and typingsInstaller, which they never reach. Nothing was installed or run."
notes: "Reviewed 2026-11-26; the addendum of 2026-11-30 covers the parser calls, the module load and the hash pin. No npm provenance, unsigned release commits and a mutable GitHub release, so the integrity is the pin. The 6.0 branch has had no commit since 2026-04-15. 7.0.2, the Go port, is not this record."
risks: []
conditions:
  - "Exact pin as the only devDependency in a committed lockfile with the integrity above, checked before the install: exactly the root and typescript entries, 6.0.3 from registry.npmjs.org, dev true, no .npmrc or other lockfile."
  - "Installed only by npm ci --ignore-scripts; tsc called by its path, never through npx, which in CI fetches an unrelated package named tsc when the local one is missing."
  - "Only tsc --noEmit --strict -p tsconfig.json and the parser calls; never tsserver, typingsInstaller, watch, build, trace or profile modes, plugins or a language service."
  - "Parser: only createSourceFile with fixed options and no declaration-file name, preProcessFile and createScanner with a fixed method list, on text the gate reads itself, from lib/typescript.js imported by relative path in one module, under --disallow-code-generation-from-strings."
  - "The SHA-256 of lib/typescript.js (569177652966bd528c319171c7dd22860dbf72bde116cbc4f644f1d02bb12e39), lib/tsc.js and lib/_tsc.js is checked before every load. Parse diagnostics fail closed, with a canary at load."
  - "tsconfig.json: no plugins, extends only inside the repository, an explicit types list, no incremental, composite or tsBuildInfoFile, and on a protected path."
  - "NODE_DISABLE_COMPILE_CACHE=1 or a job-local cache, never NODE_ENV=development, no secrets in the job; never loaded at application runtime."
  - "Reviewed for CI on Linux runners and an offline worker VM. A version, integrity or lockfile change, a new script, dependency or publisher, or an advisory needs a new review."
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
| Verdict | pass with conditions |
| Pin | sha512 integrity above |
| Install scripts | none |
| Dependencies | none |

## tool/npm/wrangler/4.171.0

---
id: tool/npm/wrangler/4.171.0
type: tool
title: "wrangler 4.171.0 (Cloudflare Workers and Pages CLI)"
summary: "Wrangler 4.171.0, reviewed only for pages deploy of a static folder from CI: telemetry is on by default and the closure has ranged dependencies, so it passes with a lockfile and telemetry off."
aliases: ["wrangler", "wrangler 4.171.0", "wrangler 4", "cloudflare wrangler", "wrangler pages deploy"]
status: current
observed_on: 2026-12-17
sources:
  - id: source/public-review-wrangler-4-171-0
    retrieved: 2026-12-17T00:27:21Z
    snapshot_sha256: "6e7830274645f96cbf1f9975bf175768b7ed6cf0ca76c2bcaa5474bbf6f12604"
    path: "../../../../sources/public-review-wrangler-4-171-0.md"
    read_on: 2026-12-17
links: []
unknowns: []
schema: 1
ecosystem: npm
name: "wrangler"
version: "4.171.0"
integrity: sha512-pXilcA3/5anwhJxMXvkI+FAG6s4zReAMdIVqprK14duLgAoV6/CLBsg1Zl30nUuflUCMiIWJzDvAUiFSNJDi3w==
audited: 2026-12-17
audit:
  install_scripts: 0
  capabilities: [network, process-spawn, telemetry, file-write]
  source: registry.npmjs.org
  source_read: true
reviewed: 2026-12-17
reviewer: review-agent
verdict: pass-with-conditions
evidence: "Tarball sha512 recomputed and equal to the registry; SLSA provenance names the vendor's monorepo commit c7e9f258 and its release workflow. The bundle was searched for destinations: the API, a telemetry endpoint (on by default, CI too), an npm update check and opt-in error reports. Closure of 133 packages: npm audit 0, OSV 0 with a positive control. Nothing was installed or run."
notes: "Published 2026-12-03 by trusted publishing. The first release whose closure locks ws 8.23.1, past GHSA-37g9-w4hg-h9qr, which 4.170.0 carries. pages deploy uploads every file of the folder except a short ignore list. Install scripts in the closure: esbuild, workerd, fsevents."
risks: []
conditions:
  - "Exact devDependency with a committed lockfile, installed by npm ci --ignore-scripts in a step without the token; the deploy runs the installed binary. A one-off npx download is not covered."
  - "WRANGLER_SEND_METRICS=false and WRANGLER_HIDE_BANNER=true on every run; error reports, CLOUDFLARE_API_BASE_URL and its older alias CF_API_BASE_URL unset."
  - "A token limited to Pages edit on one account, with the account id set, given only to the deploy step and never to code from a fork's pull request, so never in a pull_request_target job that checks out its head."
  - "The deployed folder holds only the public site; no functions folder or _worker.js in the working folder; no Git token left on disk; an existing Pages project named by --project-name (a new project can turn into a Workers deploy, which is not covered)."
  - "Any version, lockfile or command change needs a new review."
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
| Verdict | pass with conditions, pages deploy only |
| Pin | sha512 integrity above, with a lockfile |
| Telemetry | on by default; off by condition |

## tool/npm/xterm/addon-fit/0.11.0

---
id: tool/npm/xterm/addon-fit/0.11.0
type: tool
title: "@xterm/addon-fit 0.11.0 (xterm.js fit add-on)"
summary: "The xterm.js fit add-on 0.11.0: measures the container and resizes the terminal; reviewed with @xterm/xterm 6.0.0, whose private API it uses."
aliases: ["addon-fit", "xterm addon-fit 0.11.0", "@xterm/addon-fit"]
status: current
observed_on: 2026-12-16
sources:
  - id: source/public-review-xterm-node-pty
    retrieved: 2026-12-16T00:17:52Z
    snapshot_sha256: "bd9704d07d2e62510c07417aebdc2469c007d7f6f630207bffb37a45dbad561c"
    path: "../../../../../sources/public-review-xterm-node-pty.md"
    read_on: 2026-12-16
links: [tool/npm/xterm/xterm/6.0.0]
unknowns: []
schema: 1
ecosystem: npm
name: "@xterm/addon-fit"
version: "0.11.0"
integrity: sha512-jYcgT6xtVYhnhgxh3QgYDnnNMYTcf8ElbxxFzX0IZo+vabQqSPAjC3c1wJrKB5E19VwQei89QCiZZP86DCPF7g==
audited: 2026-12-10
audit:
  install_scripts: 0
  capabilities: []
  source: registry.npmjs.org
  source_read: true
reviewed: 2026-12-10
reviewer: review-agent
verdict: pass
evidence: "Tarball sha512 checked against the registry. Line-by-line source review in a sealed, offline run: it measures the container and resizes the terminal, with no network use. It calls a private API of xterm 6.0.0. Nothing was installed or run."
notes: "Released 2025-12-22; no npm provenance."
risks: []
conditions:
  - "Pinned and installed together with @xterm/xterm 6.0.0, from this tarball with scripts off; since it uses a private xterm API, a version change of either needs a new review."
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
| Verdict | pass |
| Pin | sha512 integrity above |
| Pairs with | @xterm/xterm 6.0.0 |

## tool/npm/xterm/xterm/6.0.0

---
id: tool/npm/xterm/xterm/6.0.0
type: tool
title: "@xterm/xterm 6.0.0 (terminal emulator for the browser)"
summary: "xterm.js 6.0.0, a terminal emulator that runs in a web page: no network, eval or clipboard handler; reviewed for a local browser terminal, with OSC 8 links off."
aliases: ["xterm.js", "xterm 6.0.0", "@xterm/xterm"]
status: current
observed_on: 2026-12-16
sources:
  - id: source/public-review-xterm-node-pty
    retrieved: 2026-12-16T00:17:52Z
    snapshot_sha256: "bd9704d07d2e62510c07417aebdc2469c007d7f6f630207bffb37a45dbad561c"
    path: "../../../../../sources/public-review-xterm-node-pty.md"
    read_on: 2026-12-16
links: [tool/npm/xterm/addon-fit/0.11.0, tool/npm/node-pty/1.1.0]
unknowns: []
schema: 1
ecosystem: npm
name: "@xterm/xterm"
version: "6.0.0"
integrity: sha512-TQwDdQGtwwDt+2cgKDLn0IRaSxYu1tSUjgKarSDkUM0ZNiSRXFpjxEsvc/Zgc5kq5omJ+V0a8/kIM2WD3sMOYg==
audited: 2026-12-10
audit:
  install_scripts: 0
  capabilities: []
  source: registry.npmjs.org
  source_read: true
reviewed: 2026-12-10
reviewer: review-agent
verdict: pass-with-conditions
evidence: "Tarball sha512 checked against the registry. Line-by-line source review in a sealed, offline run, its deciding findings read again: no network use, no eval or new Function, no OSC 52 clipboard handler, DOM rendering through textContent; the shipped bundles match their source maps. Terminal output can still make OSC 8 links whose target differs from the text (medium), repaint the screen and flood the renderer (low). Nothing was installed or run."
notes: "Released 2025-12-22; no npm provenance. Reviewed for a terminal page served only from the loopback address."
risks: []
conditions:
  - "Installed from this tarball with scripts off from a committed lockfile, or its lib files and css vendored; served by the application's own server, never from a CDN."
  - "An OSC 8 handler that drops links is registered before any data is written; allowProposedApi stays false, windowOptions at its default, and no link, clipboard or image add-on is loaded."
  - "Terminal-derived text (title, output) is never rendered as HTML elsewhere on the page; trusted status stays outside the terminal, and queues are bounded."
  - "Served only from the loopback address; the server checks Host and Origin on every request and a token made at each start, which never goes into a URL or a log."
  - "A major version bump needs a new review."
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
| Verdict | pass with conditions |
| Pin | sha512 integrity above |
| Install scripts | none |
