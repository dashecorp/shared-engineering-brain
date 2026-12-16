# Security review: axe-core 4.14.1 as a dev and test dependency

A stripped public copy of a private security review dated 2026-12-01, written by the reviewer. It keeps the findings, the pins, the hashes and the conditions, in generic words. The project, its repository, the people, the machine paths and every e-mail address are left out.

**Scope.** Adding `axe-core` as an exact-pinned devDependency of a small web project, for one job: running the axe accessibility rules against pages that the project itself serves, in its tests and in CI. It would never be imported by application code, never be part of a deployed bundle, and never run against a page the project does not control.

**Version.** `latest` was **4.14.1**, published 2026-11-16T11:56:28Z, 15 days old on the review date. It was the newest stable release that cleared a 14-day cooling rule. The previous stable, 4.14.0 (2026-10-05), is the fallback. The `next` tag was a canary (`4.14.1-canary.32d9bd5`) and the `patch` tag 4.0.3; neither is used.

**Method.** Nothing was installed and no package code was run: no Node on the package, no install, no import. Only these were done:

1. Registry reads: the package metadata, the attestation bundle, the registry key set, download counts, OSV and the GitHub advisory database.
2. The tarball fetched with scripts off into a new empty folder, extracted with `tar` into another, and read as data with `grep`, `sed`, `diff` and a few small Python scripts in isolated mode that parse JSON or count characters.
3. The tarball's sha512, sha1 and sha256 computed and compared with the registry.
4. The registry's ECDSA signature checked with `openssl`, with a negative control.
5. The release commit, tag, workflow and the shipped non-built files compared with the upstream repository through the GitHub API.

Paths below are inside the package (`package/` in the tarball). Line numbers are from `axe.js`.

## 1. Verdict

| Item | Pin | Verdict |
|---|---|---|
| `axe-core` 4.14.1 | integrity `sha512-FHfa+lmNjQZfJz1q8wKqIDwC6DExcHt/pkjNQb09a3NPjCKg2rhu5qb2S4r76ASyFNNtuFooJpZe37OgudVGtQ==` | **Pass with conditions** (section 7) |
| The harness that gives axe a DOM (jsdom, Playwright, Puppeteer) and the `@axe-core/*` wrappers | none | **Not covered.** Each needs its own review (section 6) |
| Use in production code, in a shipped bundle, against third-party pages, through npx or `@axe-core/cli`, or from canary tags | none | **Not covered** |

**The main points.**

- **The tree is one package.** `dependencies`, `peerDependencies`, `optionalDependencies` and `bundledDependencies` are all absent from the published `package.json`. The lockfile gains exactly one entry. The about 30 `devDependencies` listed there are the maintainers' build tools, which consumers never get.
- **No install-time code.** No `preinstall`, `install`, `postinstall` or `prepare` in the published manifest. The git repository has a `prepare` script (husky), and the publish step strips it.
- **It is a library, not a runner.** `main` is `axe.js`, a browser-side bundle. In plain Node it does nothing useful: it needs a `window` and a `document`. So the larger trust decision is what supplies the DOM (section 6).
- **The cleanest signal:** every release since 4.11.1 is published by npm trusted publishing (OIDC) from the upstream `deploy.yml` workflow, with SLSA provenance, and the repository has no security advisory. Provenance proves where a package was built, not that the source is benign (section 3.3).

## 2. Trust signals

| Signal | Finding |
|---|---|
| Source repository | The upstream `axe-core` repository, created 2015-06-10, MPL-2.0, 7,943 stars, 1,013 forks, not archived, last push 2026-11-30, 501 open issues, owned by the vendor's company organisation |
| npm package | `axe-core`, created 2015-06-08. 1,691 listed versions, most of them canary builds. Stable cadence: 4.11.0 (2025-10), 4.11.1 (2026-01), 4.11.2 to 4.11.4 (2026-03 and 04), 4.12.0 (2026-06), 4.12.1 (2026-06), 4.13.0 (2026-08), 4.14.0 (2026-10), 4.14.1 (2026-11-16) |
| Downloads | 110,203,993 in the week 2026-11-24 to 2026-11-30; 488,367,668 in the last 30 days. For comparison `@axe-core/playwright` 26.0 M a week, `pa11y` 0.31 M a week |
| npm maintainers | Four accounts, all the vendor's staff or role accounts. The `contributors` field names six of the vendor's people |
| Top committers | Three of the vendor's maintainers with 972, 971 and 437 commits; then 147 by another contributor and 133 by dependabot |
| Publisher of 4.14.1 | The GitHub Actions trusted-publishing identity, Node 24.22.2. The same publisher signed 4.11.1, 4.11.2, 4.11.3, 4.11.4, 4.12.0, 4.13.0, 4.14.0 and 4.14.1. 4.11.0 was the last release published by a person account |
| Release commit | `c3f48c6357ceafa6677492091adbf89a72cad527`, "chore(release): v4.14.1", 2026-11-16T11:24:45Z, **GitHub signature valid** (a merge commit with two parents). The tag `v4.14.1` points to it. The GitHub release was created by the Actions bot at 11:52:32Z and is not marked immutable |
| Advisories | OSV for npm `axe-core`: **0** records, so no malware record either. GitHub advisory database: **0**. Repository security advisories: 0. `npm audit` was not run (nothing was installed); the two sources above cover the pinned version |
| Governance | A single vendor, with an active public issue tracker and a documented release process. Several large projects depend on it (Playwright, Cypress, Storybook and Lighthouse integrations) |

## 3. Release artifact

### 3.1 Registry and tarball facts

| Fact | `axe-core` 4.14.1 |
|---|---|
| Published | 2026-11-16T11:56:28.504Z (last modified 2026-11-23T18:22:37Z, when the next canary touched the package document) |
| Licence | MPL-2.0 |
| Files and unpacked size | 31 files, 3,437,349 bytes |
| `dist.integrity` | `sha512-FHfa+lmNjQZfJz1q8wKqIDwC6DExcHt/pkjNQb09a3NPjCKg2rhu5qb2S4r76ASyFNNtuFooJpZe37OgudVGtQ==`, **recomputed from the tarball: identical** |
| `dist.shasum` (sha1) | `14d8a6f3f085afd126b8b5ca1e42e50e17fb1d99`, **recomputed: identical** |
| Tarball SHA-256 (computed) | `e6b0ce02b84d892e2e33e403485e7f3d6c29e2be6df65daf44d89ba564139745` |
| `axe.js` SHA-256 | `fd334aa2da229d401b8f58a11644cd1ae520d8a2418a74905988f2db940ffd4b` (`sha256-/TNKotoinUAbj1ihFkTNGuUg2KJBinSQWYjy25QP/Us=`) |
| `axe.min.js` SHA-256 | `29348999450cdf2849a8e70b7912fc2da85a849da39c0d0d5394f51d4a9ed95c` (`sha256-KTSJmUUM3yhJqOcLeRL8LahahJ2jnA0NU5T1HUqe2Vw=`) |
| Dependencies | **None** |
| Lifecycle scripts | **None** that npm runs on install. The manifest's `scripts` are the maintainers' development scripts (`build`, `test`, `pretest`, `prebuild`, `postbuild`, `version`, `release`, the integration scripts and so on), which run only inside the package's own checkout, never in a consumer's |
| `bin` | none |
| `engines` | at least Node 4 (`>=4`) |
| `files` | `axe.js`, `axe.min.js`, `axe.d.ts`, `sri-history.json`, `locales/`, `LICENSE-3RD-PARTY.txt`, `gather-internals.js`, plus `LICENSE`, `README.md` and `package.json` |

Tarball contents by size: `axe.js` 1,482,679 bytes; `axe.min.js` 653,780 bytes; 21 locale JSON files (2.7 to 94 KB each); `axe.d.ts` 20 KB; `sri-history.json` 17 KB; `gather-internals.js` 7 KB; the licence files and `package.json`. No binary, no `.node`, no `.wasm`, no shell script, no hidden file, no symlink.

### 3.2 Registry signature

`dist.signatures` carries two entries, both with keyid `SHA256:DhQ8wR5APBvFHLF/+Tc+AYvPOdTpcIDqOhxsBHRwC7U`, npm's current key, with no expiry in the registry's key list. Both verify with `openssl` over the message made of the package name, version and integrity, and both fail with the message changed by one byte (the negative control). That the same key id appears twice is odd but harmless; it may come from the trusted-publishing path.

### 3.3 Provenance

The registry attestation of `axe-core@4.14.1` holds two statements, a publish attestation and a SLSA v1 provenance statement. Both name the subject `pkg:npm/axe-core@4.14.1` with sha512 `1477dafa...d546b5`, which, converted from the base64 of the integrity, **equals** `dist.integrity`. The provenance names:

- the builder: a GitHub-hosted runner, workflow `.github/workflows/deploy.yml` of the upstream repository, ref `refs/heads/master`, event `push`, run 43857526364 attempt 1;
- the source commit `c3f48c6357ceafa6677492091adbf89a72cad527`, which is exactly the signed release commit and the commit the tag points to.

The workflow, read at that commit, waits for the repository's test workflow to succeed, installs with pnpm from the lockfile, builds, validates the package and publishes through OIDC (`id-token: write`, a protected registry environment). Every action in it is pinned by commit SHA.

**Limits of this check.** The Sigstore certificate chain and the Rekor inclusion proof were **not** verified cryptographically; that needs an install. Provenance is not a safety signal on its own: in 2026-08 the `keyv` and `cacheable` packages were trojanized with valid provenance, because the attacker pushed to the source repository. For axe-core the source repository's review process is the trust anchor (section 3.4).

### 3.4 Source comparison

| File | Result against git at `c3f48c63` |
|---|---|
| `axe.d.ts`, `LICENSE`, `LICENSE-3RD-PARTY.txt`, `sri-history.json`, `locales/_template.json`, `locales/de.json`, `locales/nb.json`, `locales/README.md` | **byte-identical** |
| `package.json` | the same keys and values, the same `scripts` except that `prepare` (husky) and `packageManager` (`pnpm@11.17.0`) are dropped; `dependencies` absent in both |
| `axe.js`, `axe.min.js`, `gather-internals.js` | **cannot be byte-compared.** They are build outputs and are not in the git tree. Reproducing them needs the maintainers' toolchain, which would run third-party install and build code, so it was not done |

Consistency checks on the built files that need no run:

- `sri-history.json` in the tarball (and in git, identical) lists for 4.14.1 `axe.js` `sha256-/TNKotoinUAbj1ihFkTNGuUg2KJBinSQWYjy25QP/Us=` and `axe.min.js` `sha256-KTSJmUUM3yhJqOcLeRL8LahahJ2jnA0NU5T1HUqe2Vw=`. **Both equal the shipped files.** This is the maintainers' own record, written by the release script in the signed release commit, so it corroborates that the artifacts are what the repository's build produced, without being independent of the maintainers.
- `axe.js` and `axe.min.js` carry the same set of 6 distinct URLs (section 4), the same number of `XMLHttpRequest` (1), `importScripts` (1) and `new Function` (6) sites, and the same MPL header.

## 4. Static findings in the shipped code

The searches ran over `axe.js` (readable, 1.48 MB, 38,786 lines after bundling, indented and not obfuscated) and were cross-checked against `axe.min.js`.

| Concern | Finding |
|---|---|
| Install scripts | None (section 3.1) |
| Network: `fetch`, `WebSocket`, `EventSource`, `sendBeacon`, `import()`, dynamic script creation, `importScripts` | **None**, except that `importScripts` appears once, at line 659, as a feature test inside the bundled `es6-promise` polyfill, never called |
| `XMLHttpRequest` | **One site** (line 24292, `parseCrossOriginStylesheet`). It requests, with a GET and a timeout, a stylesheet **that the page under test links to** and that the browser cannot read through `cssRules` (cross-origin). The text goes into axe's CSSOM model for the colour-contrast and visibility rules and is never sent anywhere. A test page that links an external stylesheet (a font CDN, for instance) makes the test browser request it again. Axe's `preload` option controls this |
| Hard-coded URLs | 6 distinct, none contacted by the library: the MPL licence address (licence header), the W3C SVG namespace string (compared with `node.namespaceURI`), the vendor's rule-help prefix (used to build the `helpUrl` string in results; **a string, not a request**), a link to the upstream `context.md` (an error message), and two core-js licence strings |
| Telemetry, analytics, beacon, crash reporting | **None** found. No cookie, `localStorage`, `sessionStorage` or `indexedDB` access (0 hits each) |
| `eval` | 0 hits |
| `new Function` | **6 sites** (lines 4622, 4637, 4672, 5029, 33576, 34269), and the standard polyfill idiom `Function('return this')()` for the global object (lines 710, 1109 and 1783). Four sites are in the bundled doT.js template compiler (message templates). Line 33576, `createExecutionContext`, turns a string that starts with `function` in a check's spec into a function, for custom checks given to `axe.configure()`. Line 34269, `addCheck`, does the same for message strings that start with `function`. The inputs are **rule and check definitions, locale files and what the test code passes to `axe.configure`**, not page content; page text and attributes reach only doT, as data. So the locale and custom-check inputs must be the project's own (condition 6). A page with a strict Content-Security-Policy and no `'unsafe-eval'` may block these paths; this was not tested |
| `child_process`, `fs`, `require()` | No `child_process` or `fs`. One `require(` string, at line 710, inside the vertx probe of `es6-promise`, wrapped in a `try` and dead outside vertx. `process.nextTick` and `process.env.NODE_ENV` are read at lines 662, 6447 and 8586 (a bundled colour library reads `NODE_ENV` to silence a console warning) |
| `innerHTML` | One site (line 24451): axe sets the `innerHTML` of a temporary style element to a fixed string (`* { pointer-events: all }` or `* { visibility: visible }`) while it measures. A fixed string, no page data |
| `postMessage` | Used by axe's **frame messenger** (lines 16140 to 16307) between the top window and iframes **of the page under test** that also run axe: JSON strings with an axe-specific channel marker and an origin check against the target window. This is how axe collects results from iframes. It stays in the browser page, but it is a real channel, so pages that embed untrusted iframes are out of scope (condition 5) |
| Obfuscation | **None.** No escaped string tables, no packed code, no base64 blob (0 runs of 200 or more base64 characters), no bidi or zero-width characters in any JS (0). `axe.min.js` is an ordinary minification of the same code with no source-map link. `axe.js` is pure ASCII; `axe.min.js` has 17 non-ASCII characters, letters the minifier kept as literals |
| Bundled third-party code | `LICENSE-3RD-PARTY.txt` lists it: colorjs.io, core-js-pure, css-selector-parser, doT.js, emoji-regex, es6-iterator, es6-promise, event-emitter, is-promise, lru-queue, typedarray and weakmap-polyfill (MIT), and `d`, `es5-ext`, `es6-symbol`, `es6-weak-map`, `ext`, `memoizee`, `next-tick`, `timers-ext` and `type` (ISC). They are **inlined** in `axe.js`, so they are not in the lockfile and `npm audit` cannot see them. That is normal for a self-contained bundle, and it is why a vulnerability in one of them is fixed only by a new axe-core release (core-js is 3.51.0 by its licence string) |
| Runtime privileges | Page JavaScript in the browser that the test harness drives, with that page's privileges. It reads the DOM and computed styles of the page and returns a results object to the caller. It writes no files, starts no processes and opens no connections beyond the one stylesheet case |
| `gather-internals.js` | A readable bundle that records `ElementInternals` of custom elements; no network, no storage |

## 5. Licence: MPL-2.0

MPL-2.0 is a **file-level (weak) copyleft** licence.

- **Used unmodified as a devDependency in tests and CI, it brings no obligation** beyond keeping the licence files that are already in the package. It is not distributed with the product, and no source of the project becomes MPL.
- A **modified** `axe.js` (or any MPL file) that is **distributed** must have its source offered under MPL-2.0. The project's own separate files keep their terms. Patching axe in place is therefore both unneeded and outside this review (condition 4).
- A **copy** of `axe.min.js` in a repository or a deployed asset keeps its header (the MPL notice must appear in every copy) and ships with `LICENSE-3RD-PARTY.txt`. Under this review the file is not copied anywhere (condition 2).
- The bundled MIT and ISC parts need their notice kept, which `LICENSE-3RD-PARTY.txt` does.
- MPL-2.0 has no network-use clause (it is not AGPL). No licence blocker for this use.

## 6. Alternatives and what is not covered

| Option | Trust and cost | Assessment |
|---|---|---|
| **axe-core 4.14.1 directly** | 1 package, 0 dependencies, 4 vendor maintainers, trusted publishing, 110 M downloads a week | **Recommended engine.** Needs a DOM supplier |
| **Pa11y 10.0.0** (`pa11y`, `pa11y-ci`) | `pa11y` 10.0.0 (2026-11-26, LGPL-3.0-only, 0.31 M a week) depends on 9 packages, among them `puppeteer ^25.9.0` (a Chromium download on install), `@pa11y/html_codesniffer` and **axe-core ~4.13.0**, plus `bfj`, `envinfo`, `mustache`, `commander`, `semver` and `node.extend`. `pa11y-ci` adds `node-fetch`, `cheerio`, `globby`, `lodash` and `wordwrap` | **Not recommended here.** It contains axe-core anyway, one minor older, plus Puppeteer and a browser download, so it is a strict superset of the risk, and the LGPL adds a licence review. Its HTML_CodeSniffer runner is a second rule engine with no use here |
| `@axe-core/playwright`, `@axe-core/puppeteer` 4.14.1 | The same vendor team, MPL-2.0, one dependency (`axe-core ~4.14.1`, a tilde range, so the lockfile must pin it); needs `playwright-core` (a peer) and a browser | **Reasonable later**, once a browser harness is chosen and reviewed. Not covered here |
| `jest-axe`, `cypress-axe`, `axe-playwright` (MIT, 2.2.2, untouched since 2025-09) | Third-party wrappers over axe-core with more dependencies (`axe-html-reporter`, `junit-report-builder`) and other maintainers | **Not recommended.** More code for no benefit to plain Node tests |
| `html_codesniffer` alone (BSD-3-Clause, 0.12 M a week) | A single engine, a smaller community, fewer rules and releases | Not preferred |
| **The project's own checks** (a small module that parses the generated HTML and asserts `lang`, one `h1`, labels for inputs, `alt`, landmark roles, link text, focus order and `aria-*` validity) | Zero new dependencies, readable in an hour, runs in the existing test runner with no DOM. Covers the static structural 60 to 70 percent of what matters for a form-and-table app; does **not** cover colour contrast, computed accessible names, focus visibility, visibility and layout (target size), where axe is strong | **A valid fallback and a good first slice** when no new dependency is wanted |

**Risks and what is not covered.**

1. **The harness is the bigger decision.** axe-core runs inside a browser DOM. Tests that are plain Node requests against a local server have no browser and no jsdom. Using axe means adding one of: **jsdom** (a large dependency tree; it supports axe's structural rules but has no layout, so colour contrast, target size and visibility rules come back incomplete or are skipped); or **Playwright** or **Puppeteer** (a browser binary downloaded at install time: a far bigger surface, and a post-install download that conflicts with installs that keep scripts off). Neither is covered by this review; each needs its own review first, and "axe-core passed" is no verdict on the harness.
2. **Provenance is only as good as the source repository.** The upstream repository has two owners of the release process and a signed release commit, but the review could not inspect branch protection (404 without admin rights) and could not rebuild the bundle (section 3.4). A malicious change merged to `master` would still carry valid provenance. This is the same residual risk as for every package of this class, and one more reason for the exact pin and a new review on any version change.
3. **The bundle is large and self-contained:** 1.48 MB plus 21 locales, inlining core-js, doT, memoizee and others, which `npm audit` cannot see. OSV and the advisory database were queried for axe-core itself (0); the vendor's release notes are where dependency bumps show.
4. **The `new Function` sites** (section 4) make a strict page policy on the test page a problem, and make locale files and custom check definitions executable input. In this use they are the project's own.
5. **A frame messenger** talks across the iframes of the page. With the project's own pages and no third-party frames it is inert.
6. **A single vendor.** All four npm maintainers belong to it. Trusted publishing limits a takeover of one npm account (a token alone cannot publish), but not a takeover of the source repository.
7. **Release rate.** Stable releases come every 1 to 2 months, with a canary on most pushes. Following the `latest` tag automatically would pull in unreviewed code, hence the exact pin.
8. **No advisory in 11 years does not mean none will come.** A package with 110 M downloads a week is a high-value target; the 2026-08 `keyv` and `cacheable` takeover shows that the trusted-publishing path can be abused by an attacker who controls the repository.

## 7. Conditions

1. **Exact pin and lockfile.** `"axe-core": "4.14.1"` in `devDependencies`, with no `^`, `~`, `latest` or `next`. A committed `package-lock.json` whose `node_modules/axe-core` entry has `version` 4.14.1, `resolved` the registry.npmjs.org tarball and `integrity` `sha512-FHfa+lmNjQZfJz1q8wKqIDwC6DExcHt/pkjNQb09a3NPjCKg2rhu5qb2S4r76ASyFNNtuFooJpZe37OgudVGtQ==`. The lockfile gains exactly **one** new entry; any other new entry in the same change is outside this review.
2. **Installed and run only like this.** `npm ci --ignore-scripts --no-audit --no-fund` from the lockfile, in CI and locally. No npx axe, no `@axe-core/cli`, no install of a dist-tag, no copy of `axe.min.js` into application source, a public folder or any deployed bundle, and no loading from a CDN or from the vendor's site. The test code reads the file from `node_modules/axe-core/axe.min.js` (or `axe.js`) and injects it into the page under test, and a check shows that the deployed bundles do not contain it.
3. **Test and CI only, with no secrets.** It runs in the tests and in CI on pages served from localhost or the project's own hosted copy, in a job that holds no deploy credentials or tokens beyond what the tests already need. Application code and anything that runs in production never import it.
4. **The package is not modified:** no patching of `node_modules/axe-core`, no fork, no patch tool (MPL-2.0, section 5).
5. **Own pages only.** It is pointed only at pages the project serves, never at third-party sites or at pages with untrusted iframes: the stylesheet fetch and the frame messenger act on whatever the page links or embeds.
6. **Configuration inputs are the project's own.** `axe.configure(...)` and `locale` come from committed files only. A check definition, a message string starting with `function`, or a locale is never built from page content, an environment variable or a network response.
7. **Integrity is verified.** The change that adds the dependency, and every later change to its lockfile entry, shows `npm audit signatures` passing (it needs the install, so it runs in CI, where the install is already contained) and the integrity above. A CI step may also compare the tarball's sha512 with this review's value.
8. **No harness is covered by this review.** No Playwright, Puppeteer, jsdom or `@axe-core/*` wrapper goes into the same change without a review of its own. The zero-dependency alternative (section 6, last row) stays open.
9. **No vendor cloud services:** no browser extension of the vendor for this purpose, no watcher or hub reporter, no network-reporting plugin. Results go to the test output only.
10. **A new review on any version change.** A new axe-core version, a patch included, needs a new review entry: at least a diff of `package.json`, the registry's `dependencies` and `scripts`, a new search of `axe.js` for the items of section 4, the integrity and provenance subject match, the OSV and advisory check, and the publisher and 14-day cooling check. A dependency bot may open the change but not merge it. A new review is also due on any change of maintainers or publisher (anything other than the GitHub Actions OIDC identity), or on a new `dependencies` or install-script field.
11. **Licence hygiene.** The MPL header and `LICENSE-3RD-PARTY.txt` stay unedited in any copy that ever leaves `node_modules`.

## 8. What was not checked

- The Sigstore certificate chain and Rekor inclusion of the provenance (they need `npm audit signatures`, which needs an install).
- A rebuild of `axe.js`, `axe.min.js` and `gather-internals.js` from source (it would run the maintainers' build tooling).
- Behaviour at run time: no browser or jsdom was started. The statements about the XHR, `postMessage` and `new Function` sites come from reading the code, not from observing a run.
- A Content-Security-Policy interaction test.
- Branch protection and the security settings of the upstream repository (not readable without admin rights).
- The dependencies of the `@axe-core/*` wrappers and of `pa11y` were read only from the registry's dependency lists, not audited.
