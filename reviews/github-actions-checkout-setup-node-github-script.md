# Security review: actions/checkout 7.0.1, actions/setup-node 6.5.0 and actions/github-script 9.0.0

A stripped public copy of a private security review dated 2026-12-17, written by the reviewer. It keeps the findings, the pins and the conditions, in generic words. The repositories, people and approvals of the use are left out. The review recommends; approval is a separate, private decision.

**Scope.** Three of GitHub's own actions, used in the workflows of a static website: checking out the repository, setting up Node for a deploy tool, and a small inline script that comments on pull requests. Some of those jobs hold a deploy token.

**Method.** Each tag was resolved to its commit through the GitHub API. `action.yml` and the shipped `dist/` entry files were read as text at that commit, searched for network calls, credential handling and code execution. The GitHub advisory database and OSV were queried. Nothing was run.

## Pins

| Action | Tag in use | Commit | Notes |
|---|---|---|---|
| `actions/checkout` | `v7.0.1` | `3d3c42e5aac5ba805825da76410c181273ba90b1` | Released 2026-07-20; the moving tag `v7` points to the same commit. The commit shows as verified |
| `actions/setup-node` | `v6` (moving) | `249970729cb0ef3589644e2896645e5dc5ba9c38` | `v6` and `v6.5.0` point to this commit, released 2026-07-14, the last v6 release; v7.2.0 is the newest major. The commit shows as verified |
| `actions/github-script` | `v9.0.0` | `3a2844b7e9c422d3c10d287c895573f7108da1b3` | The annotated tag `v9.0.0` (object `d746ffe3…`, unsigned) and the tag `v9` both point to this commit, released 2026-04-09. The commit shows as verified |

**Publisher.** All three are published by GitHub in its own `actions` organisation. A moving major tag such as `v6` can be moved to any commit by whoever can push tags there; a full commit SHA cannot.

## What each does

**actions/checkout 7.0.1** (`runs: node24`, `main` and `post` both `dist/index.js`, 1,452,503 bytes).

- Fetches the repository with the system `git`, or through the REST API at `api.github.com` when no suitable `git` exists.
- With `persist-credentials` at its default `true`, it writes the token as an `AUTHORIZATION: basic` extra header into a credentials file in the runner's temp folder and points the repository's Git config at it with `includeIf` entries. Every later step of the job, and any code it runs, can read that token until the post step removes it.
- No telemetry or other destination was found beyond the GitHub host.

**actions/setup-node 6.5.0** (`runs: node24`, `main` `dist/setup/index.js`, 3,662,644 bytes; `post` `dist/cache-save/index.js`, 3,281,403 bytes, when the job succeeds).

- Uses the runner's tool cache when it holds the requested version. Otherwise it reads the version manifest from the `main` branch of `actions/node-versions` (a moving branch) or the release index of `nodejs.org`, and downloads the archive from there, or from a mirror when the `mirror` input is set. **No checksum of the downloaded archive was found**; only TLS protects it.
- **Caching is on by default**: when `package.json` names npm in `packageManager` or `devEngines.packageManager`, it restores and saves the npm cache with the Actions cache service, unless `package-manager-cache: false`. A cache restored in a job that holds a token can carry content written by another run.
- With `registry-url` it writes an `.npmrc` that reads `NODE_AUTH_TOKEN`. Its `token` input defaults to the job's token, used for the manifest download.

**actions/github-script 9.0.0** (`runs: node24`, `main` `dist/index.js`, 2,231,146 bytes).

- Runs the `script` input as the body of an `AsyncFunction`, with `github` (an authenticated REST and GraphQL client), `context`, `core`, `exec`, `glob`, `io` and `require` in scope. It is a way to run arbitrary JavaScript with the job's token; the action adds no sandbox.
- The only network destination is the GitHub API, or `base-url` when set.
- Its risk is the script text: a `${{ }}` expression inside `script` is pasted into the code before it runs, so a pull request title, branch name or comment can become code.

## Advisories

- **GitHub advisory database:** no advisory affects any of the three actions. Positive control: the same query returns advisories for `tj-actions/changed-files` and `actions/download-artifact`.
- **OSV:** no hit for the three versions, but the positive controls also returned nothing, so OSV is not evidence for this ecosystem here.

## Verdicts

| Action | Verdict |
|---|---|
| `actions/checkout` 7.0.1 | **Pass with conditions** |
| `actions/setup-node` 6.5.0 | **Pass with conditions** |
| `actions/github-script` 9.0.0 | **Pass with conditions** |

## Conditions

1. **Pinned by full commit SHA**, the version in a trailing comment: `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1`, `actions/setup-node@249970729cb0ef3589644e2896645e5dc5ba9c38 # v6.5.0`, `actions/github-script@3a2844b7e9c422d3c10d287c895573f7108da1b3 # v9.0.0`. A moving tag is not covered.
2. **checkout:** `persist-credentials: false` in every job that runs third-party code or holds another secret; the job's token permissions as narrow as the job needs.
3. **setup-node:** an exact `node-version`, never a range, `latest` or an LTS alias; `check-latest` false; no `mirror`; `package-manager-cache: false` (and no `cache` input) in any job that holds a deploy token.
4. **github-script:** the script is fixed text in the workflow; values from the event reach it only through `env` and `process.env`, never through `${{ }}` inside `script`; the job's `permissions` grant only what the script calls; it never runs on `pull_request_target` with code from the pull request.
5. **A new review** for any new SHA, a patch release included.

## What was not checked

- That each `dist/` bundle matches its source at the same commit; the bundles were searched, not rebuilt or read line by line.
- The tag objects' and commits' signatures beyond the verified flag the API reports.
- The node archives that setup-node would download.
