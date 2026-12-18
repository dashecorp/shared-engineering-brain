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
