# Bundle: harnesses

Whole records of type harness in id order, 2 records from harness/anthropic/claude-code to harness/openai/codex. Each record follows a heading that names its id, as its file reads in this release; a relative link in a record is relative to that file.

## harness/anthropic/claude-code

---
id: harness/anthropic/claude-code
type: harness
title: Claude Code
summary: "Claude Code 2.1.352: CLAUDE.md files load root to working folder; AGENTS.md only when no CLAUDE.md counts; auto memory on by default."
aliases: [claude code, claude-code]
status: current
observed_on: 2026-12-18
sources:
  - id: source/claude-code-memory
    retrieved: 2026-12-18T09:40:17Z
    snapshot_sha256: "fe5bdaa3176dbefac21e773f131dad0b5f4b491c73fba2825722b0a0203641e7"
    path: "../../../sources/claude-code-memory.md"
    read_on: 2026-12-18
  - id: source/claude-code-context-window
    retrieved: 2026-12-18T09:40:17Z
    snapshot_sha256: "e8d7d16270b2c9a22b442317f795325798f7216bb075bee8540395c15e4699a5"
    path: "../../../sources/claude-code-context-window.md"
    read_on: 2026-12-18
  - id: source/claude-code-skills
    retrieved: 2026-12-18T09:40:18Z
    snapshot_sha256: "d469a2e58edec91b0acf72aa9f81dba19bd9fe678658022f579fd7e8c7b135ce"
    path: "../../../sources/claude-code-skills.md"
    read_on: 2026-12-18
  - id: source/claude-code-mcp
    retrieved: 2026-12-18T09:40:18Z
    snapshot_sha256: "c6cf50b31e30307fbc24b7b5e344826826a68ba13d7ffb60f233fb5bbfc702d2"
    path: "../../../sources/claude-code-mcp.md"
    read_on: 2026-12-18
  - id: source/claude-code-changelog
    retrieved: 2026-12-18T09:40:19Z
    snapshot_sha256: "9dd1f1564fbd37785d195c87b7b346b7de830d7a1834367230c6f5184a96f165"
    path: "../../../sources/claude-code-changelog.md"
    read_on: 2026-12-18
links: [provider/anthropic]
unknowns: [memory.exportable]
schema: 1
provider: provider/anthropic
name: Claude Code
version: "2.1.352"
instruction_files:
  order: [managed CLAUDE.md, user CLAUDE.md in .claude of the home folder, CLAUDE.md or .claude/CLAUDE.md per folder from the top down, CLAUDE.local.md after each, subfolder files on demand]
  precedence: All found files are joined, not overridden; a file nearer the working folder is read later.
  agents_md: "Read only when no CLAUDE.md, .claude/CLAUDE.md or CLAUDE.local.md is in or above the working folder (the default since 2.1.277); a setting can load both."
size_limit: "A file over 4 MiB is skipped; subfolder and path-scoped files are cut at 40,000 characters with a 200K window; MEMORY.md loads its first 200 lines or 25KB."
imports: "@path in CLAUDE.md or AGENTS.md, relative to the importing file, up to four hops; a project file's imports from outside the working folder need a one-time approval."
memory:
  where: "projects/PROJECT/memory/ in .claude of the home folder: a MEMORY.md index plus topic files; one per git repository"
  on_by_default: true
  editable: true
  exportable: null
mcp:
  transports: [stdio, http, sse, websocket]
  config: "Local and user scope in .claude.json in the home folder, project scope in .mcp.json; project servers need approval."
skills:
  agent_skills: true
  locations: ".claude/skills in the home folder and from the working folder up to the repository root, nested folders, plugins, managed settings."
compaction: "Project-root CLAUDE.md, unscoped rules and auto memory reload from disk; nested files and path-scoped rules reload only on demand."
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-18"
provenance:
  - change: "2026-12-18"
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

Facts from the vendor's documentation on the observed date, in our own words. Reading AGENTS.md needs 2.1.277 or later; before 2.1.281 some sessions read CLAUDE.md only. Auto memory is off by default in self-hosted environments. Invoked skill bodies come back after a compact up to a token limit. No memory export is documented.

## harness/openai/codex

---
id: harness/openai/codex
type: harness
title: Codex CLI
summary: "Codex 0.179.0: one AGENTS.md per folder from the project root down, global file first, 32 KiB by default; local memories off by default."
aliases: [codex, codex cli, openai codex]
status: current
observed_on: 2026-12-18
sources:
  - id: source/codex-agents-md
    retrieved: 2026-12-18T09:40:20Z
    snapshot_sha256: "15167173a6d6fc26ffd0dc4f67c8f2db92d3619d891dac69825c9fc5b4ec27d9"
    path: "../../../sources/codex-agents-md.md"
    read_on: 2026-12-18
  - id: source/codex-config-advanced
    retrieved: 2026-12-18T09:40:24Z
    snapshot_sha256: "dc861223e174c8cd79089eb180d0a537a494ae7af6d1c6d810cab8f69ae9bcf7"
    path: "../../../sources/codex-config-advanced.md"
    read_on: 2026-12-18
  - id: source/codex-memories
    retrieved: 2026-12-18T09:40:21Z
    snapshot_sha256: "d6d7b958a9654641d1403ff25e707dfd40a805bf2c03043bbf941e23329f9efc"
    path: "../../../sources/codex-memories.md"
    read_on: 2026-12-18
  - id: source/codex-skills
    retrieved: 2026-12-18T09:40:21Z
    snapshot_sha256: "0a08d733f9f4e5898e064e18e1235d3638e50ffd842210356c66f4388c0289ad"
    path: "../../../sources/codex-skills.md"
    read_on: 2026-12-18
  - id: source/codex-mcp
    retrieved: 2026-12-18T09:40:22Z
    snapshot_sha256: "a10253e2da8e0fa14958b17ac34eda7aec28e12741df3a2a2e0890e5c469c6d4"
    path: "../../../sources/codex-mcp.md"
    read_on: 2026-12-18
  - id: source/codex-releases
    retrieved: 2026-12-18T09:40:25Z
    snapshot_sha256: "e06c694fb0348f2ccad22f595c9dbf4b08a2652eee93082f67f4ecb4d0a08f58"
    path: "../../../sources/codex-releases.md"
    read_on: 2026-12-18
links: [provider/openai]
unknowns: [imports, memory.editable, memory.exportable, compaction]
schema: 1
provider: provider/openai
name: Codex CLI
version: "0.179.0"
instruction_files:
  order: [AGENTS.override.md or AGENTS.md in CODEX_HOME, AGENTS.override.md or AGENTS.md or a fallback name per folder from the project root down]
  precedence: At most one file per folder; files are joined root first, so a file nearer the working folder comes later and wins.
  agents_md: "AGENTS.md is the native file; other names only through project_doc_fallback_filenames."
size_limit: "project_doc_max_bytes, 32 KiB by default; files stop being added once the joined size reaches it. Empty files are skipped."
imports: null
memory:
  where: "Generated files under CODEX_HOME (default ~/.codex), memories_v2/ in a fresh home or memories/ if present"
  on_by_default: false
  editable: null
  exportable: null
mcp:
  transports: [stdio, streamable-http]
  config: "One mcp_servers table per server in ~/.codex/config.toml, or .codex/config.toml in a trusted project."
skills:
  agent_skills: true
  locations: ".agents/skills from the working folder up to the repository root, ~/.agents/skills, /etc/codex/skills, system skills."
compaction: null
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-18"
provenance:
  - change: "2026-12-18"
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

Facts from the vendor's documentation on the observed date, in our own words. The AGENTS.md page calls the 32 KiB cap a limit on the joined size; the advanced configuration page says it is how much is read from each file. The docs call the memory files generated state and advise against editing them by hand. No memory export, import syntax or list of what reloads after a compact is documented. The version is the latest tag of the release list.
