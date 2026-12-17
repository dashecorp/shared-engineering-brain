# Security review: wrangler 4.171.0 for deploying a static site to Cloudflare Pages from CI

A stripped public copy of a private security review dated 2026-12-17, written by the reviewer. It keeps the findings, the pins, the hashes and the conditions, in generic words. The repositories, people and approvals of the use are left out. The review recommends; approval is a separate, private decision.

**Scope.** One use: a CI job that uploads a folder of static files to an existing Cloudflare Pages project with `wrangler pages deploy`, authenticated by a Cloudflare API token in the job's environment. Pull request previews use the same command. Local development (`wrangler dev`), Workers deploys, Pages Functions, containers and every other command are not covered.

**Method.** The package tarball was downloaded into an empty folder, its SHA-512 recomputed and compared with the registry, and its files read as text. The dependency closure was resolved into a lockfile with install scripts off and nothing installed. The registry metadata, the npm provenance attestation, the npm audit report, OSV and the GitHub advisory database were queried. Nothing was installed or run.

## Package

| Field | Value |
|---|---|
| Version | 4.171.0, published 2026-12-03T19:48:52Z; `latest` was 4.175.0 on the day of the review |
| Integrity | `sha512-pXilcA3/5anwhJxMXvkI+FAG6s4zReAMdIVqprK14duLgAoV6/CLBsg1Zl30nUuflUCMiIWJzDvAUiFSNJDi3w==` (recomputed from the tarball; shasum `4b25f6096d5625a65f5629c5825a41ae60bfb62a`) |
| Contents | 30 files, 9,254,786 bytes unpacked; `wrangler-dist/cli.js` is one 8.6 MB bundle |
| Publisher | GitHub Actions through npm trusted publishing; one maintainer account, the vendor's publisher account |
| Provenance | SLSA v1 attestation: the vendor's monorepo, commit `c7e9f2586e3f30cdcca9d575d9b18d5f7157577b` on `refs/heads/main`, workflow `.github/workflows/changesets.yml`, a GitHub-hosted runner. Its subject digest equals the integrity above. The signatures were not verified |
| Install script | None in wrangler itself |
| Runtime | needs Node.js 22.12.0 or later |

**Why this version.** The review wanted a version at least 14 days old. 4.170.0 (2026-12-01) is older, but its closure locks `ws` 8.21.0, which GHSA-37g9-w4hg-h9qr (high, a memory exhaustion through automatic pong replies, published 2026-12-01) affects; npm audit flags it through miniflare. 4.171.0 is the first release whose closure locks `ws` 8.23.1, the fixed line. It was 13 days and 4 hours old when the review was written and reached 14 days at 19:48Z on the day of the review.

## The dependency closure

- **133 packages**, all from the npm registry with a sha512 integrity; the registry's integrity equals the lockfile's for all 133. 60 are optional platform packages. 76 carry an npm provenance attestation.
- **Exact pins at the top, ranges below.** wrangler, miniflare and workerd pin their dependencies exactly, but the Cloudflare API client 5.2.0 declares caret ranges (`node-fetch`, `formdata-node`, `agentkeepalive`, `abort-controller`, the Node types), so a run without a lockfile resolves the newest matching versions on each run. Example: `form-data` 4.0.7, published 2026-12-08 with no provenance, reached the closure through `@types/node-fetch`.
- **Install scripts:** `esbuild` 0.28.2 and `workerd` 1.20261201.1 (each checks for its platform binary package and, when it is missing, installs it or downloads the tarball from the registry), and `fsevents` 2.3.3 (macOS only). None is needed by `pages deploy` of static files: both binaries come as optional platform packages that the lockfile holds, and `pages deploy` starts neither for a folder with no Functions.
- **Published in the 30 days before the review:** wrangler, miniflare, workerd and its five platform packages, `@cloudflare/workers-utils` 0.61.0 and `@cloudflare/kv-asset-handler` 0.5.1 (all with provenance, from the vendor), `ws` 8.23.1 and `form-data` 4.0.7 (no provenance).

## Advisories

- **npm audit** of the lockfile: 0 vulnerabilities.
- **OSV:** 0 hits for all 133 name and version pairs. Positive control: the same query returned GHSA-37g9-w4hg-h9qr for `ws` 8.21.0.
- **GitHub advisory database for wrangler:** five advisories, none affecting 4.171.0 (the newest, GHSA-36p8-mvp6-cv38, affects 4.0.0 to below 4.59.1).

## What the code does, for this use

Read in `wrangler-dist/cli.js` and `bin/wrangler.js`.

| Behaviour | Where | Default | With the conditions |
|---|---|---|---|
| The launcher re-runs Node on `wrangler-dist/cli.js` as a child process with an IPC channel | `bin/wrangler.js` | Always | Unchanged |
| API calls with the token as a bearer `Authorization` header to `api.cloudflare.com/client/v4`, unless `CLOUDFLARE_API_BASE_URL` names another base | the auth and fetch helpers; base at the environment variable reader | Always | Both base variables unset (`CLOUDFLARE_API_BASE_URL` and `CF_API_BASE_URL`) |
| `pages deploy` asks the API for a short-lived upload token for the project, then calls `/pages/assets/check-missing`, `/pages/assets/upload` and `/pages/assets/upsert-hashes` | the Pages upload code | Always | Unchanged; the only destination |
| Usage telemetry: a POST to `sparrow.cloudflare.com/api/v1/event` per command, with a random device id kept in the global config folder, the version, OS, Node version, package manager, CI flags, command and argument names | `src/metrics/metrics-dispatcher.ts` | **On**, in CI too, unless `DO_NOT_TRACK` is `1` or `true`, `WRANGLER_SEND_METRICS` is false, or the config says no | Off: `WRANGLER_SEND_METRICS=false` |
| A check for the Cloudflare agent skills, which can query `api.github.com` | the telemetry property `currentAgentSkillsInstalled` | Only with telemetry on | Off with telemetry |
| Skills update prompt and install | `runSkillsUpdateFlow` | Skipped in CI and when not interactive | Not reached |
| Update check: a GET of the package document from `registry.npmjs.org`, cached for an hour in the temp folder, printed only; nothing is downloaded or installed | the banner and `update-check.ts` | On, with the banner | Off: `WRANGLER_HIDE_BANNER=true` |
| Error reports to the vendor's Sentry, relayed through `platform.dash.cloudflare.com` | `src/sentry/index.ts` | **Off**: `WRANGLER_SEND_ERROR_REPORTS` defaults to false, so the consent prompt is never shown | Off |
| Files written outside the deployed folder | the metrics config file in the global config folder; the update-check cache in the temp folder; `.wrangler/` and a debug log when enabled | | Ephemeral runner |

**What `pages deploy` uploads.** Every regular file under the folder named on the command line, symbolic links skipped, minus `_worker.js`, `_redirects`, `_headers`, `_routes.json`, `functions`, `.wrangler`, and any `.DS_Store`, `node_modules` or `.git`. So `pages deploy .` from a repository root publishes the workflow files, the package manifest, the lockfile and every other tracked file next to the pages. A `functions` folder or a `_worker.js` file in the working folder makes wrangler build and upload a Worker with esbuild, which this review does not cover.

**The token.** Read only from `CLOUDFLARE_API_TOKEN` (or the legacy key and e-mail pair), sent only to the API base; no path that writes it to disk was found for a token taken from the environment. Any code that runs in the same step, install scripts included, can read it from the environment.

## Verdict

**Pass with conditions** for the stated use.

## Conditions

1. **Exact version and a lockfile.** wrangler 4.171.0 is an exact devDependency with a committed lockfile holding the integrity above, installed by `npm ci --ignore-scripts` in a step that has no Cloudflare token. A one-off `npx` with only the top version pinned is not covered: it resolves the ranged packages afresh on each run and runs three install scripts in the step that holds the token.
2. **Run from the lockfile.** The deploy step runs the installed binary (`npx --no-install wrangler`, or `node_modules/.bin/wrangler`), never a download.
3. **Telemetry and update check off.** The deploy and preview steps set `WRANGLER_SEND_METRICS=false` and `WRANGLER_HIDE_BANNER=true`; `WRANGLER_SEND_ERROR_REPORTS` stays unset or false; `CLOUDFLARE_API_BASE_URL` and its older alias `CF_API_BASE_URL` stay unset.
4. **A narrow token.** An API token limited to Cloudflare Pages edit on the one account, with `CLOUDFLARE_ACCOUNT_ID` set; it is given only to the deploy step, never to a job that runs code from a pull request of a fork, so never to a `pull_request_target` job that checks out the pull request's head. Previews from pull requests get no token unless the pull request comes from the same repository.
5. **Deploy only the site.** The folder named in `pages deploy` holds only the files meant to be public, and no `functions` folder or `_worker.js` exists in the working folder. The project named by `--project-name` already exists: when wrangler detects an AI agent and the project is new, it can deploy to Workers static assets instead, which this review does not cover.
6. **No Git credentials left on disk** in the job: the checkout step keeps no token for later steps.
7. **A new review** for any version change, a patch included, any lockfile change, or another wrangler command.

## Residual risk

- The bundle is 8.6 MB of compiled code. The review searched it for network destinations, the token, telemetry and update paths; it did not read it line by line, and it did not rebuild it from the attested commit.
- 57 packages of the closure have no provenance; their code was not read. The lockfile pins them.
- The attestation's signatures were not verified offline.
