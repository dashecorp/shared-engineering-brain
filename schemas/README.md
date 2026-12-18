# Record format and schemas

Every record is one Markdown file: YAML frontmatter between two `---` lines, then a short Markdown body. The frontmatter holds the facts; the body is a short table of the facts and, where needed, a few lines of conditions.

## Schemas

JSON Schema, draft 2020-12, schema version 1. The envelope holds the fields every record has; each type schema lists them and adds its own.

| File | Record | File of a record |
|---|---|---|
| `envelope.schema.json` | The shared fields, and definitions the types use | |
| `model.schema.json` | A model: limits, modalities, dates, lifecycle and list prices | `records/model/<provider>/<name>.md` |
| `compute.schema.json` | A GPU rental rate | `records/compute/<provider>/<name>.md` |
| `provider.schema.json` | A provider and its official pages | `records/provider/<name>.md` |
| `source.schema.json` | A watched source and its collection recipe | `sources/<name>.md` |
| `tool.schema.json` | A security review of one tool at one exact version | `records/tool/<ecosystem>/<name>/<version>.md` |
| `program.schema.json` | The public terms of a startup program | `records/program/<provider>/<name>.md` |
| `plan.schema.json` | The public terms of a provider's subscription plan: prices, seats, sign-in, sharing and device rules, usage limits, included tools and admin controls | `records/plan/<provider>/<name>.md` |
| `harness.schema.json` | How an AI agent harness behaves at one release, from its vendor's documentation: instruction files and their order, caps, imports, built-in memory, MCP client, skills and what reloads after a compact. No `x-null-means`: every null is an unknown | `records/harness/<provider>/<name>.md` |
| `review.schema.json` | The `review` block the publish job adds to each exported record | |
| `provenance.schema.json` | The `provenance` block the publish job adds to each exported record | |
| `inbound.schema.json` | `inbound.json`: the records of other public brains that cite a record here (not a record) | `inbound.json` |

The schemas of the private record types (approvals, consumers, verifications, disclosures and test cases) are not published.

**Rules every record follows:**

- **Path.** A record's file is `records/<id>.md`. The one exception is a source, `source/<name>`, whose file is `sources/<name>.md`.
- **Two kinds of state.** `status` is about the record: `current` or `superseded`, the two states of the Brain Standard v0.1. `lifecycle` is about the thing itself, such as a retired model, and only the types that have one carry it. A retired model has a `current` record whose `lifecycle` is `retired`.
- **Unknown is written as unknown.** A value the source does not give is `null`, and every field that is `null`, at any depth, is named under `unknowns` by its dotted path with list positions left out: `pricing.batch_input` for the `batch_input` of a line of `pricing`. Every name under `unknowns` is such a field. A value is never 0 and never a guess for unknown.
- **Some nulls are values.** A field whose schema carries `x-null-means` gives its `null` a meaning, and that null need not be named under `unknowns`: a price line's `condition` (the line always applies), a program tier's `currency` (a discount in percent), a risk's `advisory` (no public advisory id), and in a plan a price line's `condition` (the line always applies), `seats.max` (no published maximum) and an included tool's `condition` (always included). Such a null may still be named under `unknowns` when the value is in fact not known. `x-null-means` is the Brain's own schema annotation; a JSON Schema validator that does not know it ignores it.
- **Decimals are quoted strings**, prices among them: `"3.00"`.
- **Small.** An exported record is at most 4,300 bytes. The file written here is at most 3,800 bytes, every byte counted, which leaves room for the `review` and `provenance` blocks the publish job adds. The owner raised both limits from 3,500 and 4,000 on 2026-12-10, when the Brain Standard's source lines were added.
- **Links resolve.** Every id under `links`, `sources` and `supersedes` exists. A record named under `supersedes` has `status: superseded`, and nothing is deleted.
- **The Brain Standard v0.1.** The records follow the Brain Standard v0.1, and its checker reads every record under `records/`:
  - Each entry of `sources` names, besides its `id`, `retrieved` and `snapshot_sha256`, the source's file relative to the record (`path`, quoted, since it starts with a dot) and the day it was read (`read_on`, the date of `retrieved` in UTC).
  - A superseded record names the record that replaced it under `successor`: the record that names it under `supersedes`. A current record has no `successor`.
  - A record under `records/` has no comment: the standard's checker accepts none.
- **Derived blocks.** An author never writes `review` or `provenance`. The publish job adds both to the exported copy, so a record in a release has them and a record in this tree does not.

**Tool record ids.** A tool record's id is `tool/<ecosystem>/<name>/<version>`, lower case, and these rules keep it inside the id pattern:

- **Ecosystem** is the registry the artifact comes from: `npm`, `nuget`, `maven`, `pypi`, `github-actions`; `tarball` is a vendor's download archive outside a package registry, such as an SDK or a JDK. One record per platform archive: the platform is part of the name (`dotnet-sdk-linux-arm64`).
- **Name** drops an npm scope's `@` (`@biomejs/biome` is `biomejs/biome`; the `name` field keeps `@biomejs/biome`). A Maven artifact is `<group>/<artifact>` (`org.xerial/sqlite-jdbc`) in the id and in the `name` field, whose pattern has no `:`.
- **Version** is the exact version, with `+` written as `_` (`25.0.5.1+2` is `25.0.5.1_2`). The record's `version` field keeps the registry's own spelling.

**Formats.** The Brain's own check applies `format: date` as a real calendar date, `format: date-time` as a UTC time ending in `Z`, and `format: uri` as an `https` URL without credentials, fragment, whitespace or backslash, at most 2,048 characters. A validator that treats `format` as an annotation still gets `https` from the patterns.

## Frontmatter: a strict YAML subset

The frontmatter is written in a small subset of YAML. The check that guards this repository parses it with its own code and rejects anything outside the subset, naming the line. Everything inside the subset is valid YAML, so any YAML parser reads a record unchanged, with the one difference noted under [Dates](#dates).

The point is that the meaning of a record never depends on which YAML library reads it, and that nothing in a record can hide text from a reviewer.

### File

- The file starts with a line `---`. The first later line `---` closes the frontmatter, and the body follows it.
- UTF-8, LF line endings, no byte order mark.
- Nowhere in the file, frontmatter or body: a tab or any other control character except the line feed; a format character (soft hyphen, zero-width characters, bidirectional controls); a private-use character; a default-ignorable code point; a variation selector; a Unicode tag character (U+E0000 to U+E007F); the Unicode line and paragraph separators (U+2028, U+2029); the blank Braille pattern U+2800. The same rule holds for every file under `public/`, which also may not hold a NUL character or bytes that are not UTF-8.
- No trailing whitespace. Blank lines are allowed.
- A comment is a line whose first non-space character is `#`, or text after a value that starts with a space and `#`.

### Structure

- The top level is a mapping, its keys at the left margin.
- A key is lowercase ASCII letters, digits and underscores, starts with a letter, and is at most 64 characters long. Keys are unique within their mapping.
- A key is never one of the words YAML parsers read differently: `y`, `n`, `yes`, `no`, `on`, `off`, `true`, `false`, `null`. A YAML 1.1 parser reads the key `on` as the boolean `true`, so the schemas name a day `date`, never `on`.
- An entry is `key: value`, with exactly one space after the colon.
- A nested mapping or list follows a line `key:` that has no value, indented by exactly two spaces.
- A list item is `- value`, indented two spaces under its key. An item that is a mapping has its first key on the `- ` line and its other keys aligned with the first.
- A list of scalars may instead be written in brackets on one line: `[a, b, "c, d"]`. Brackets do not nest.
- At most 6 levels deep.

```yaml
sources:
  - id: source/example-pricing
    retrieved: 2026-11-11T12:40:00Z
    snapshot_sha256: "0000000000000000000000000000000000000000000000000000000000000000"
    path: "../../../sources/example-pricing.md"
    read_on: 2026-11-11
aliases: [example 1, example-model-1]
```

### Values

| Written | Read as |
|---|---|
| `null` | an unknown value |
| `true`, `false` | a boolean |
| `0`, `-12` | an integer: no leading zero, no `+`, at most 2^53 - 1 in size |
| `2026-11-11`, `2026-11-11T12:40:00Z` | a date, or a date and time in UTC; kept as text |
| `"text"` | a string. The only escapes are `\"` and `\\`, and it closes on the same line |
| any other plain text | a string |

**These must be quoted:**

- a value that starts with one of `- ? : , [ ] { } # & * ! | > ' " % @` or a backtick;
- a value that contains `: ` or ` #`, or ends with `:`;
- a value that starts with a digit, `+`, `-` or `.` and is not an integer or a date. Decimals, prices among them, are written as quoted strings: `"3.00"`;
- the words that YAML parsers read differently: `yes`, `no`, `on`, `off`, `y`, `n`, `~`, `=`, and `true`, `false` or `null` in any other capitalisation;
- inside brackets, an item that contains a bracket, a brace, `?` or `:` (a URL in a list is quoted: `["https://example.com/a"]`).

**Not in the subset:** anchors and aliases, tags, block scalars (`|`, `>`), single-quoted strings, `{...}` mappings, values over several lines, several documents, directives, complex keys (`?`) and merge keys.

### Dates

A YAML 1.1 parser, or a YAML 1.2 parser that has the timestamp type, reads a plain date as a date object. In the Brain a date is text: compare dates as strings, as the schemas describe them (`format: date`, `format: date-time`).

## Provenance lines

Every commit that changes a record (under `records/` or `sources/`) ends with five lines, in this order, a value that is not known written as `unknown`:

```
Brain-Model: <model id, unknown, or none for a person>
Brain-Effort: <effort setting, unknown, or none>
Brain-Harness: <claude-code, opencode, codex, unknown, or none>
Brain-Tokens: <unknown, or input=<n> cached_input=<n> output=<n>>
Brain-Cost: <unknown, or usd=<decimal> basis=<subscription|api|credits|unknown>>
```

The record schemas allow `review` and `provenance` on release copies. The source checks reject either field on an authored record. The publish job builds each record's `provenance` block from the trailers (`provenance.schema.json`). They are git trailers: only other trailers may follow them, directly, with no blank line between, and no other line of the message has a `Brain-` key in any letter case. A model id may end with a bracketed variant, such as `claude-opus-4-1[1m]`. The values become public, so the leak gate's denylist applies to them. The check requires them on every commit that changes a record and on a merge commit whose own change touches a record.

**The description of a pull request that changes a record ends with them too.** Every change is squash-merged, and the squash commit, the one that reaches the main branch, takes its message from the pull request's title and description, so each merged change carries one block: the description's. The block goes at the very end of the description, after any attribution lines; other trailers, such as `Co-Authored-By:` or `Claude-Session:`, may follow it directly, with no blank line between. When the commits of a pull request name different models, the description names the model that wrote most of the record change. GitHub re-flows each line of the description longer than 72 characters, outside code blocks, when it builds the squash commit, so each line of the block, and of the trailers after it, is at most 72 characters long. After the description, GitHub may add a blank line, a line of nine dashes and `Co-authored-by:` lines; the check allows exactly those after the block of a squash commit. A description that ends like this passes:

```
Adds the pricing record of the example provider.

Generated with an AI coding agent.

Brain-Model: claude-opus-5-5
Brain-Effort: unknown
Brain-Harness: claude-code
Brain-Tokens: unknown
Brain-Cost: unknown
Claude-Session: <the session link>
```
