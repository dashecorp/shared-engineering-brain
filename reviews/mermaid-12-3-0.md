# Security review: Mermaid 12.3.0 for static brain sites (client-side, build-time SVG, or off)

A stripped public copy of a private security review dated 2026-12-10, written by the reviewer. It keeps the findings, the pins, the hashes and the conditions, in generic words. The repositories, the people, the machine paths and the open questions to the owner are left out. The review recommended; approval is a separate, private decision.

**Scope.** Static documentation sites built by a site kit on Quartz 5.1.0, under the conditions of the [Quartz 5.1.0 review](quartz-5-1-0.md). That review's condition 10, "No Mermaid for now", keeps the only Quartz plugin that renders Mermaid (obsidian-flavored-markdown) off. This review asks whether that can change, and how. Three options are compared:

- **(A)** vendored Mermaid run in the reader's browser, loaded only on pages with a diagram, pinned by hash;
- **(B)** Mermaid rendered to SVG at build time (mermaid-cli and headless Chrome) in the offline build;
- **(C)** Mermaid kept off, with a link to GitHub's rendering.

**Method.** Nothing was installed, built or run.

- **Metadata:** the npm registry documents of `mermaid`, `@mermaid-js/mermaid-cli` and `puppeteer`; the npm provenance attestations; GitHub releases and repository data.
- **Tarballs, for reading only:** `mermaid` 12.3.0, `@mermaid-js/mermaid-cli` 12.2.0 and `@quartz-community/obsidian-flavored-markdown` 2.1.3, fetched from registry.npmjs.org into empty folders and unpacked with `tar`. The mermaid tarball's sha512 matches the registry's `dist.integrity`. No package script ran.
- **Dependency closures:** lockfiles written from registry metadata only, with scripts off and a cut-off date of 2026-11-26, in empty folders. That creates no `node_modules` (checked).
- **Bundled versions:** `pnpm-lock.yaml` at the tag `mermaid@12.3.0`, read from GitHub.
- **Advisories:** the GitHub advisory database, OSV with a positive control, and `npm audit` on the lockfiles.
- **Code:** `dist/mermaid.min.js` was searched and its render path read in place (minified). The render path of mermaid-cli's `src/index.js` was read. The site kit's configuration, page policy and output gate were read in full.
- Everything read from packages was treated as untrusted text.

## Verdict

| Option | Verdict | Why, in one line |
|---|---|---|
| **(B) Build-time SVG**, served as images | **Recommended**, under the conditions in section 9 | Mermaid runs only in CI, contained. Readers get static SVG with no script, and the page policy does not change |
| **(C) Off, with a GitHub link** | **Acceptable now; the default until B exists** | Nothing changes in the kit. The link helps readers of public sites only |
| **(A) Client-side, vendored** | **Not recommended** | Needs inline styles in the page policy on every page, puts 5.5 MB of third-party code in every reader's browser, and ships the EPL-2.0 code of ELK without its licence |
| Mermaid through obsidian-flavored-markdown 2.1.3 | **Fail** (as in the Quartz review) | It imports 11.4.0 from cdnjs with `securityLevel: "loose"` and brings rehype-raw, embeds and a build-time tweet fetch |

**Version: mermaid 12.3.0** (npm 2026-11-03T13:18:31Z), the newest stable release at least 14 days old. It has no advisory.

## 1. Version

| Version | npm publish | GitHub release | Age on 2026-12-10 | Note |
|---|---|---|---|---|
| **12.4.1** (`latest`) | 2026-12-01T15:51:37Z | 2026-12-01T15:41:26Z | 9 days | Fixes a hang when a container is nested inside itself. No advisory |
| 12.4.0 | 2026-11-27T13:55:22Z | 2026-11-27T13:50:10Z | 13 days | Features: grid and `layered` layouts, `agentflow` |
| **12.3.0** | **2026-11-03T13:18:31Z** | **2026-11-03T13:11:16Z** | **37 days** | **Chosen.** Bumps DOMPurify to 3.4.17 for GHSA-55q2-fjhq-7xh7 and GHSA-6688-9rhm-gjv2 |
| 12.2.0 | 2026-10-13 | 2026-10-13 | 58 days | |
| 12.0.0 | 2026-09-10 | 2026-09-10 | 91 days | Breaking: ELK bundled and the default layout; ES2024, Safari 17.4 and later, Node 22.12 and later |
| 11.17.2 | 2026-08-25 | none | 107 days | The last 11.x. The low KaTeX advisory is fixed only in 12.x |
| 13.0.0-beta.5 (`v13-beta`) | 2026-12-04 | none | 6 days | A pre-release, **published by a personal account with no provenance**. Not a candidate |

- **Why not 12.4.1:** it was 9 days old, eligible on 2026-12-15. Its hang fix is a denial of service against a renderer (no advisory). In option B that costs at most a CI timeout, which condition 6 bounds.
- **12.x and 11.x.** The `backport` tag now serves 10.x (10.9.8). 12.x is the line with the DOMPurify bump and the KaTeX fix. The next re-pin is expected to be 12.4.x.

## 2. Trust signals

| Signal | Finding |
|---|---|
| Repository | `mermaid-js/mermaid`, owned by the `mermaid-js` organisation, created 2014-11-01. MIT. 91,416 stars, 9,593 forks, 2,029 open issues and pull requests, last push 2026-12-10 |
| npm | The package was created 2014-12-02. Five maintainer accounts, the author's among them |
| Publishing | Every 12.x stable release was published by **GitHub Actions through trusted publishing**, with SLSA v1 provenance. For 12.3.0 the attestation names the repository `mermaid-js/mermaid`, workflow `.github/workflows/release.yml` on `refs/heads/master`, commit `2086904e76c692331e34a45d7cc3bc30860d040e`, a GitHub-hosted runner. Its subject digest (`e35d774d…`) is the tarball's sha512. The signature was not verified here |
| Exception | The `13.0.0-alpha` and `-beta` pre-releases were published from a maintainer's personal account, **without provenance**. A token on that account can publish to the package. Pins that do not follow dist-tags are not reached by this; it is the account risk to watch |
| Release cadence | 12.0.0 to 12.4.1 in 82 days: six releases. Changesets name each pull request and its author |
| Security process | Advisories are published through GitHub (16 in the database, section 5). 11 were published in 2025 and 2026, and every one was fixed within its release line |
| mermaid-cli | `mermaid-js/mermaid-cli`. 12.2.0 (2026-11-02) was published by GitHub Actions with provenance: workflow `release-publish.yml` at tag `12.2.0`, commit `1423a0d7967d275a9d360ba0617f569550827c8b`. Six npm maintainer accounts |

## 3. The package

| Fact | mermaid 12.3.0 |
|---|---|
| Tarball | `mermaid-12.3.0.tgz`, 26,280,147 bytes, `sha512-4113TdXeLAsMruJ79OpFL5O8+LTFXhQqZ260rF3tgUmiNAtRm4Uume04I+65PRN6yZ69J4f8rVYWW8zRk65UYw==` |
| Unpacked | 123,623,192 bytes, 1,405 files (mostly ESM chunks, source maps and types) |
| Install scripts | None (`scripts` has no `preinstall`, `install`, `postinstall` or `prepare`) |
| `dist/mermaid.min.js` | The **single-file IIFE** build that sets `globalThis.mermaid`: **5,537,838 bytes**; 1,581,915 with gzip -9; 1,187,603 with brotli q11. SHA-256 `336df803d87a38b70a01e736e666c8f7601d2ce42f5e47c8fafe5d721074b9a3`; SRI `sha384-HHW54r639fK42Ip0coGF3mz8oSiGn0eEoWNTLs75X7H63pLSDBa0Tqs0RwGmLlXE`. No `sourceMappingURL` comment and no dynamic `import()` |
| `dist/mermaid.esm.min.mjs` | 30,936 bytes, plus **210 chunk files** (24,638,109 bytes) loaded with `import()` |
| Licence | `LICENSE` is MIT, 1,089 bytes. **The bundle also contains elkjs** (`org.eclipse.elk.*`), which is `EPL-2.0 OR GPL-3.0-or-later`. Its licence text is in neither the bundle nor the tarball |

The Quartz review called vendored Mermaid "a tree of ESM chunks". That holds for the ESM build; `mermaid.min.js` is one file, so option A does not need 211 files.

## 4. Dependencies

Mermaid's builds **bundle** their dependencies. Readers under option A would run the versions inside the bundle, not whatever npm resolves for a lockfile, so both are listed.

| Library | Declared range (12.3.0) | Inside the bundle (pnpm lockfile at the tag) | Resolved for a lockfile (before 2026-11-26) |
|---|---|---|---|
| dompurify | ^3.4.17 | **3.4.17** (the bundle reports `version="3.4.17"`) | 3.5.0 |
| d3 | ^7.9.0 | 7.9.0 | 7.9.2 |
| elkjs | ^0.12.0 | 0.12.0 | 0.12.2 |
| dagre-d3-es | 7.0.14 | 7.0.14 | 7.0.14 |
| khroma | ^2.1.0 | 2.1.0 | 2.1.0 |
| katex | ^0.18.0 | 0.18.11 (in the bundle) | 0.18.10 |
| cytoscape (with fcose 2.2.0 and cose-bilkent 4.1.0) | ^3.34.0 | 3.34.0 | 3.35.0 |
| marked | ^16.3.0 | 16.3.0 | 16.4.2 |
| stylis | ^4.3.6 | 4.3.6 | 4.4.0 |
| @braintree/sanitize-url | ^7.1.2 | 7.1.2 | 7.1.2 |
| @iconify/utils | ^3.0.2 | 3.0.2 | 3.1.7 |
| @mermaid-js/parser (langium 4.4.0, chevrotain 13.2.0) | ^2.0.1 | a workspace link | 2.0.1 |
| roughjs | ^4.6.6 | 4.6.6, **patched by Mermaid** (a pnpm `patch_hash`) | 4.6.6 |
| dayjs, es-toolkit, d3-sankey, @upsetjs/venn.js, ts-dedent, lodash-es | | 1.11.21, 1.45.1, 0.12.3, 2.0.0, 2.2.0, 4.18.1 | 1.11.23, 1.53.2, 0.12.3, 2.0.0, 2.3.0, 4.18.1 |

The resolved closure of `mermaid@12.3.0` alone has **116 packages**. All come from registry.npmjs.org, none has an install script, and one is optional. Licences: MIT 67, ISC 33, Apache-2.0 6, BSD-3-Clause 6, `(MPL-2.0 OR Apache-2.0)` 1 (dompurify), `EPL-2.0 OR GPL-3.0-or-later` 1 (elkjs), Unlicense 1, and 1 without a field.

The option B closure (`@mermaid-js/mermaid-cli` 12.2.0, `mermaid` 12.3.0 as an override, `puppeteer` 25.19.0, resolved before 2026-11-26) has **202 packages**. **One has an install script, `puppeteer`**: `postinstall` runs `install.mjs`, which downloads a browser. It also brings `@mermaid-js/mermaid-zenuml` 1.0.1, `@fortawesome/fontawesome-free` 7.3.1, `@fontsource` fonts, `ws` 8.23.0 and `chromium-bidi`.

## 5. Advisories

**Mermaid itself.** The GitHub advisory database lists 16 advisories. **None affects 12.x.** The 11 published since August 2025 were fixed in 11.10.0, 11.15.0 or 11.16.1:

| Published | Advisories | Kind |
|---|---|---|
| 2025-08-19 | GHSA-7rqq-prvp-x9jh, GHSA-8gwm-58g9-j8pw | XSS (sequence labels, architecture `iconText`) |
| 2026-05-11 | GHSA-ghcm-xqfw-q4vr, GHSA-xcj9-5m2h-648r, GHSA-87f9-hvmw-gh4p, GHSA-6m6c-36f7-fhxh | HTML injection (`classDef`), CSS injection (`classDefs`, configuration), a Gantt infinite loop |
| 2026-08-06 | GHSA-6x64-9x62-f2gx, GHSA-c4c3-pg64-4m4v, GHSA-3rrr-jr9j-h3q3, GHSA-2v8p-3f2j-5mp7, GHSA-rhh3-jpg6-66xh | CSS injection onto sibling elements, two prototype pollutions, XY chart and radar denial of service |

The pattern matters for option A. **Most of Mermaid's advisories are injection into the host page through labels, classes or CSS.** A page that renders Mermaid inherits the next one.

**Queries for 12.3.0.**

- **OSV** returned 0 hits for all 116 packages of the resolved closure and for mermaid 12.3.0 and 12.4.1. As a positive control, the same batch returned nine advisories for mermaid 11.4.0, the version obsidian-flavored-markdown loads.
- **`npm audit`** on the lockfiles found 0 issues in either closure. **OSV** found 0 in the 202-package option B closure.
- **The bundled libraries** (versions from the pnpm lockfile, 20 checked in OSV) have **two hits, both in DOMPurify 3.4.17**:
  - GHSA-qm7q-q8h9-jg8q, moderate, fixed in 3.4.18;
  - GHSA-hrxw-jjj6-2g2j, high, fixed in 3.5.0.

  Both are `SAFE_FOR_TEMPLATES` bypasses. They need a template engine (Vue, AngularJS) to compile the sanitised output again. **Mermaid never sets `SAFE_FOR_TEMPLATES`**: the only occurrence of the string in the bundle is DOMPurify's own option name. The sites have no template engine. **Not reachable.**
- **npm audit cannot see bundled copies.** An audit of a lockfile with dompurify 3.5.0 is clean while readers would run 3.4.17 from the bundle. Option A therefore needs its own check of the bundled versions. Option B runs the bundle only in CI.

## 6. What Mermaid does in a browser (from `mermaid.min.js`)

### 6.1 `securityLevel`

From the render function (`renderDiagram`) and the sanitiser (`sanitizeMore`, `setupDompurifyHooks`) in 12.3.0:

| Level | Labels | Click callbacks | Final SVG | Where it is drawn |
|---|---|---|---|---|
| `strict` (**the default**) | Through DOMPurify; links through `@braintree/sanitize-url` | **Off**: `setClickFunc` returns unless the level is `loose` | **DOMPurify again** over the whole SVG (`ADD_TAGS: ["foreignobject"]`, `ADD_ATTR: ["dominant-baseline"]`) | In the page |
| `antiscript` | The same path as `strict` in 12.3.0 | Off | The same | In the page |
| `sandbox` | The same as `strict` | Off; links get `target="_top"` | Not sanitised. Wrapped in an iframe whose source is a base64 data URL of an HTML document, sandboxed with `allow-top-navigation-by-user-activation allow-popups` | A data-URL frame with an opaque origin and no scripts |
| `loose` (Quartz's obsidian-flavored-markdown) | Not escaped | **On** (calls page functions) | **Not sanitised** | In the page |

- **Diagrams cannot raise their own level.** The keys `secure`, `securityLevel`, `startOnLoad`, `maxTextSize`, `suppressErrorRendering` and `maxEdges` are in the `secure` list, which `%%{init}%%` directives and diagram frontmatter cannot override. The defaults are `maxTextSize` 50,000 and `maxEdges` 500. A diagram can still set other keys (`theme`, `themeVariables`, `themeCSS`); the CSS-injection advisories came that way.
- **`sandbox` does not fit the kit.** It needs `frame-src data:`, and the kit has `frame-src 'none'`. A data-URL frame inherits the creator's policy container, so the page's `style-src` would still apply inside it (from the HTML standard, not tested). It also gives each diagram a fixed-height frame. **`strict` is the level to use.**

### 6.2 Eval, workers and the network

| Question | Finding |
|---|---|
| `eval` or `new Function` | **No `eval(` and no `new Function`.** Three `Function("return this")()` remain, the global lookup of lodash, which a browser short-circuits because `self` exists. `'unsafe-eval'` is not needed (to confirm in a browser) |
| Workers | One `new Worker` site, in the elkjs API, used only when a `workerUrl` is given. Mermaid's ELK runs in the page thread. `worker-src 'none'` should hold (to confirm) |
| Network | **None found.** No `fetch(` (the one match is a method of the KaTeX parser), no `XMLHttpRequest`, no `import()`, no `WebSocket`, no `sendBeacon`, no `localStorage`, no `document.cookie` |
| Absolute URLs | 39 distinct URL strings apart from the W3C namespaces. All are in comments, error messages or XML namespace strings: chevrotain.io docs (17), github.com issue links, licence addresses, the EMF and ELK namespaces of eclipse.org, lodash.com and jquery.org. None is loaded |
| Fonts | No `@font-face` and no font URL. Text uses the page's fonts or the theme's `fontFamily` |
| Icons | `registerIconPacks` loads only what the site registers. Nothing is registered by default, so architecture icons fall back to a placeholder |
| Images in diagrams | **Content can load images.** Flowchart image shapes set an SVG image `href` from the diagram (`t.img`, not URL-sanitised). Under the page policy (`img-src 'self' data:`) a remote one is blocked, but it is still a request the content chooses |
| KaTeX | Bundled (0.18.11). Math in labels renders without the KaTeX CSS, which Mermaid does not load |

### 6.3 Styles (what the page policy sees)

- **A style element per diagram.** `renderDiagram` creates a style element, sets its `innerHTML` to the generated theme CSS and inserts it into the SVG. That CSS holds the diagram's id, the theme variables and any `classDef` or `themeCSS`. The SVG returned to `mermaid.run` keeps it, and the SVG then goes into the page through `innerHTML`.
  - Under the kit's `style-src 'self'` this element is **blocked**, both during layout and in the result, so diagrams render unstyled.
  - It can only be allowed with `style-src-elem 'unsafe-inline'`. A hash is not practical: the CSS depends on the id, the theme and the diagram's own classes, so it would be known only by rendering, which is option B anyway.
- **Style attributes.** The temporary container gets a `font-family` style attribute, and edges and nodes get style attributes (for example the inline `stroke-dasharray` noted in 12.0.0). `style-src-attr 'unsafe-inline'` is already in the kit's policy.
- **CSSOM.** `new CSSStyleSheet()` with `insertRule` builds the font variables. The page policy does not govern that.

## 7. How Quartz loads Mermaid (obsidian-flavored-markdown 2.1.3)

The tarball of obsidian-flavored-markdown 2.1.3 (`sha512-p5fls4M7…j+Q79A==`, gitHead `b9b42896`) is the version in the lockfile of Quartz 5.1.0. Its `dist/index.js` confirms section 7 of the Quartz review:

- The inline script returns at once when the page has no `code.mermaid`. Otherwise it imports `mermaid.esm.min.mjs` of mermaid 11.4.0 from cdnjs: **a CDN import**, version-pinned, with no integrity, which a dynamic `import()` cannot carry.
- It calls `initialize({ startOnLoad: false, securityLevel: "loose", theme: dark ? "dark" : "base", themeVariables })`. The theme variables come from Quartz's CSS variables. It renders again on `themechange`.
- Its `pele` renderer ships the Pele ESM build from the site, with a jsDelivr fallback.
- The plugin also brings `rehype-raw` (raw HTML renders), YouTube and video embeds, and a build-time tweet fetch.

So "turning Mermaid on" in Quartz means this plugin, and every part of it conflicts with the kit's conditions. **None of the options uses it.** Nothing in Quartz 5.1.0 renders Mermaid at build time.

## 8. The options

### 8.1 (A) Vendored, client-side

**What it would take.**

1. Vendoring `mermaid.min.js` 12.3.0 from the pinned tarball, checked by SHA-256 as the kit does for d3 and pixi.js, with the MIT `LICENSE` and **the EPL-2.0 text for the bundled ELK**.
2. A loader of the kit's own, since no reviewed plugin can add a script:
   - a post-build step that adds a small kit script to **every page**: with `enableSPA: true`, Quartz swaps the body on navigation, and a script added only to diagram pages would not run after an SPA navigation;
   - on Quartz's `nav` event, the script looks for `pre > code.language-mermaid` and only then inserts the Mermaid script with its integrity (`sha384-HHW54r…`), so Mermaid loads only when a diagram is shown;
   - it calls `initialize({ startOnLoad: false, securityLevel: "strict", deterministicIds: true })` and `run({ nodes })`.
3. **Page policy:** `style-src-elem 'self' 'unsafe-inline'` added (section 6.3). The policy meta element carries `data-persist`, so the first page's policy stays for the whole SPA session; in practice the inline-style allowance would be on **every page**, or SPA navigation turned off for diagram pages. `script-src`, `worker-src`, `frame-src` and `connect-src` stay as they are (to confirm in a browser).
4. **Output gate:** the 39 URL strings in the vendored file exempted, keyed by its hash, as for pixi.js. Its check for style elements still passes, because the styles are created at run time; the gate can no longer prove that diagram pages carry no inline CSS.
5. **Advisory checks of the bundle:** OSV on the versions in Mermaid's pnpm lockfile at the pinned tag, because `npm audit` cannot see them.

**Assessment.**

- **For it:** diagrams in the page; the kit's script policy (no inline scripts, no `'unsafe-eval'`) largely stops Mermaid's script-injection advisories.
- **Against it:** the inline-style allowance is exactly the class of the 2026 CSS-injection advisories, and it widens the policy on every page, pages without diagrams included. 5.5 MB of third-party code (1.19 MB brotli) runs in the browser of every reader who opens a diagram, with about 20 bundled libraries whose versions npm cannot audit. ELK's EPL-2.0 code would be published on public sites. Every Mermaid release becomes a vendor update with a new hash and URL list. A parser hang (the 12.4.1 fix) hangs the reader's tab.

### 8.2 (B) Build-time SVG

**What it would take.** All of it is CI work; the reader gets static files.

1. **The gather job** (it has the repository): the content gate takes each mermaid fence out of the Markdown into a file named by the SHA-256 of its source. In its place it writes an image reference to `static/diagrams/` with alt text (the diagram's `accTitle`, or a generated one), and keeps the source below it as a plain code block, so search and screen readers still have the text. It refuses a diagram whose type is not on an allowlist, an `%%{init}%%` directive or diagram frontmatter `config`, and an image shape.
2. **A new render job** with `permissions: {}`, no checkout, no secrets and no environment. Its input is only the diagram files and the render kit (a `package.json` and a committed lockfile).
   - `npm ci --ignore-scripts`, so the postinstall of puppeteer never downloads a browser; then `npm audit signatures` and an audit gate.
   - It renders with **the runner image's Google Chrome**, through a Puppeteer configuration with `executablePath`.
   - The third-party code runs as `nobody`, with no-new-privs, in an empty network namespace, on read-only files, and the job proves that first.
   - The Mermaid configuration is fixed by the kit: `securityLevel: "strict"`, `htmlLabels: false` (plain SVG text elements, no foreignObject), `deterministicIds: true`, the default `maxTextSize` and `maxEdges`, no icon packs. Each diagram has a timeout.
   - Its output is one SVG per diagram, as an artifact.
3. **The build job:** a new **SVG gate** checks every SVG before it is copied into the site. It refuses script, foreignObject, iframe, image and link elements, `on*` attributes, any `href` or `xlink:href` other than a `#fragment`, any `url()` other than `#id` or a data font, `@import`, and a file over a size limit. Then Quartz builds offline, as before.
4. **The output gate** checks the `.svg` files with the same rules, and allows an image `src` into `static/diagrams/` only for names in the render manifest, with matching hashes.
5. **`_headers`:** a rule for `/static/diagrams/*`, `Content-Security-Policy: default-src 'none'; style-src 'unsafe-inline'; img-src data:; font-src data:`. An SVG opened directly as a document is then inert, even if a gate missed something. The output gate's exact `_headers` check gains that block.
6. **Page policy: no change.** An SVG shown as an image is an isolated image document. It runs no script and loads nothing from outside. Its internal style element is not subject to the page's `style-src`, and it cannot style the page. `img-src 'self'` already covers it.

**Assessment.**

- **For it:** no third-party code in any reader's browser. The page policy stays as strict as before. A Mermaid XSS or CSS-injection bug cannot reach the page: the SVG is an image, and the SVG gate refuses the constructs those advisories used. A parser hang costs a CI timeout. ELK is not distributed. The diagrams render the same for every reader.
- **Against it:** about 200 more packages and a Chrome in CI, contained but not code-reviewed. The runner's Chrome is a Google binary whose version the CI provider chooses, so it is not pinned. It is new kit code: the extraction, the render job, the SVG gate and the headers rule. The diagrams are images: their links do not work, their text cannot be selected (the source below covers that), and an image does not follow the site's theme toggle. Fonts inside an SVG shown as an image are the reader's system fonts unless mermaid-cli embeds them as data fonts (its default `fontEmbed`), so a label measured with one font can overflow with another.

### 8.3 (C) Off, with a link to GitHub

- **The present state.** A mermaid fence renders as a code block. Nothing to review.
- **Optional:** the content gate can add, under each fence, a link to the file on GitHub at the built commit. GitHub renders Mermaid in a sandboxed frame on its own origin, at a version GitHub chooses. The output gate allows outside links already; the page policy does not change.
- **Limits:** the link works for everyone only for public repositories. For a private site behind an access gate it works only for readers with access to the private repository, and it shows the repository's name and path (they are already authorised readers). The reader leaves the site to see the diagram.

### 8.4 Side by side

| Aspect | (A) Client-side | (B) Build-time SVG | (C) Off and a link |
|---|---|---|---|
| Third-party code in readers' browsers | 5.5 MB, about 20 libraries | **None** | None (GitHub's page, if followed) |
| Page policy change | `style-src-elem 'unsafe-inline'`, in practice on every page | **None**; a `_headers` rule for the SVG folder | None |
| Output gate change | 39 URL exemptions by hash | SVG checks, an image manifest, the new `_headers` block | None (or the link form allowed) |
| Content gate change | None required | Fence extraction, a diagram-type allowlist, no `init` directives or image shapes | An optional link |
| CI change | A vendor step | A render job, about 200 packages, Chrome, contained | None |
| Effect of a Mermaid XSS or CSS bug | Reaches the page, limited by the script policy | Stopped by the SVG gate and image isolation | None |
| Licence | Publishes ELK (EPL-2.0) | Publishes only the site's own SVGs | none |
| Reader experience | Diagrams in the page, themed, links work | Diagrams as images, source below | A code block and a link |

## 9. Recommendation and conditions

**Option B, with option C until B is built.** The kit's check 10 would then read "No Mermaid in the page; diagrams only as build-time SVG under the Mermaid review". Until then fences stay code.

**Conditions for B:**

1. **Pins.** `mermaid` 12.3.0 (set by `overrides` too), `@mermaid-js/mermaid-cli` 12.2.0 and `puppeteer` 25.19.0 (2026-11-25), in a committed lockfile in the kit, resolved with a cut-off date at least 14 days back. Installed only with `npm ci --ignore-scripts`. A version change is a reviewed change.
2. **Supply-chain checks on every run.** `npm audit signatures` passes. Any critical advisory fails the run, and so does a high one that is not listed with a reason and an expiry date.
3. **No browser download.** Chrome comes from the runner image, never from the postinstall of puppeteer or from `@puppeteer/browsers`. The job prints Chrome's version and fails if Chrome is missing.
4. **Containment.** The render job has `permissions: {}`, no checkout, no secrets and no environment. It takes only the diagram files and the render kit, and its output is only the SVGs. The third-party code, Chrome included, runs as `nobody` with no-new-privs in an empty network namespace on read-only files, proven before rendering. `--no-sandbox` for Chrome is acceptable only inside that containment.
5. **A fixed Mermaid configuration** from the kit: `securityLevel: "strict"`, `htmlLabels: false`, `deterministicIds: true`, the default `maxTextSize` and `maxEdges`, no icon packs. The content gate refuses `%%{init`, diagram frontmatter `config:`, image shapes, and diagram types not on the allowlist.
6. **Timeouts:** a per-diagram and a per-job limit. A hang fails the build, never the reader.
7. **The SVG gate and the output gate** as in section 8.2, items 3 and 4. SVGs are served only as images, never inlined into HTML.
8. **Headers:** the `/static/diagrams/*` policy of section 8.2, item 5.
9. **Fixtures that must fail:** a broken diagram, and hostile ones that must be refused or come out clean (a javascript-scheme link, an image with an error handler in a label, `click … call`, an image shape with a remote URL, a `classDef` with an outside `url()`).
10. **The page policy does not change.** A later need for a new source in it is a new review.

## 10. Residual risk

1. **About 200 packages and Chrome in CI, not read line by line.** Containment limits them to the diagram text and no network. If the sandbox broke, the worst case is that diagram text leaves the runner. For a private site that text is private; for a public site it is public anyway.
2. **The runner's Chrome is not pinned by the site.** The CI provider updates it with the image, so renders can change between runs.
3. **A gate bug could let a crafted SVG through.** The image context runs no script, and the SVG folder's policy makes a directly opened file inert: two layers after the gate.
4. **Mermaid's account risk:** pre-releases come from a personal account without provenance. Pins by version and integrity, and a re-pin rule that checks provenance, keep that out.
5. **Option C links** show private repository paths to readers who already have access to the site.

## Re-review if

- any pin changes: mermaid, mermaid-cli, puppeteer, or the render lockfile;
- Mermaid is wanted in the reader's browser (option A), or obsidian-flavored-markdown, Pele or another renderer is proposed;
- the page policy or `_headers` needs a new source or a looser directive;
- `securityLevel`, `htmlLabels`, icon packs, `init` directives, image shapes or a new diagram type are wanted;
- the render job needs network, a token, a checkout or a secret, or Chrome is to be downloaded instead of taken from the runner image;
- a GHSA is published against mermaid, mermaid-cli, puppeteer, or a library bundled in the pinned Mermaid (DOMPurify, KaTeX, d3, elkjs, cytoscape, marked, stylis, sanitize-url);
- a stable release is published by anything other than GitHub Actions with provenance, or the maintainers or the licence change;
- a private site with content more sensitive than its own repository starts using diagrams (the containment residual).

## Unverified

- **Nothing was run**, in a browser or in CI:
  - that `Function("return this")()` is never reached, so `'unsafe-eval'` is not needed;
  - that ELK runs in the page thread under `worker-src 'none'`;
  - that `strict` output renders under the kit's policy with inline style elements blocked (expected: unstyled);
  - how a data-URL frame inherits the policy (from the standard only);
  - Chrome on the runner image (expected from the provider's published image contents), Chrome inside an empty network namespace as `nobody`, and whether it needs `--no-sandbox`;
  - mermaid-cli 12.2.0 with mermaid 12.3.0 as an override (its range `^12.2.0` allows it);
  - font embedding, label overflow and `htmlLabels: false` for every allowed diagram type;
  - how Quartz rewrites an image link to `static/diagrams/` under a base path.
- **The bundle was searched and its render path read, not read in full.** The render path of mermaid-cli's `src/index.js` was read; the rest of the option B closure was not read, and containment is the control.
- **Provenance:** attestation payloads were read and the subject digest compared. The Sigstore signatures were not verified here; `npm audit signatures` in the job does that.
- **Bundled versions** come from Mermaid's pnpm lockfile at the tag. That the published bundle was built from it is inferred; the DOMPurify and KaTeX versions were confirmed in the bundle.
