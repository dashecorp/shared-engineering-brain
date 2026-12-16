# Security review: Quartz 5.1.0 and its plugins, for a small public documentation site built in CI

A stripped public copy of a private security review dated 2026-11-11, written by the reviewer. It holds the verdict, the main risks, the 14 conditions, the independent verification and sections 1 to 8, with the residual risk, the re-review triggers and what stayed unverified. It keeps the findings, the pins and the hashes; maintainers are named by role only, and the issues, plans, people, approvals and the later use of the kit for another site are left out. The review recommended; approval is a separate, private decision.

**Scope.** A small public documentation site with a link graph (this brain's site), built in CI from the exported public tree only, with no secrets. The review covers that use and nothing else:

- Quartz 5.1.0 at tag `v5.1.0`, its `package-lock.json` (509 packages), and the plugins of its default configuration;
- `@quartz-community/graph` 1.0.3 in full, and the patch that bundles pinned d3 and pixi.js;
- what a built page loads, and how strict a Content-Security-Policy can be;
- Mermaid; and whether the build can run with install scripts off and no network.

**Method.** Nothing was installed, built or run, and no archive was downloaded.

- **Source** was read as text at fixed commits: Quartz at `2ec28ddd04984d4827b5e1718a9d85f20eced38a`, the commit of tag `v5.1.0` (192 files; `docs/`, locale files, images and the 15 MB emoji map were skipped); every `@quartz-community/*` and `@quartz-themes/*` package in the lockfile (46), at the commit its npm metadata names as `gitHead`; and the install scripts of esbuild 0.28.2 and @parcel/watcher 2.6.0, pixi.js 8.22.0, d3 7.9.0, Quartz v4.5.2, the npm CLI v11.21.2 (npx) and hast-util-to-jsx-runtime 2.3.7.
- **Metadata:** the npm registry document of all 482 package names, the npm provenance attestation of the graph plugin, and the GitHub API (repository, commits, pull requests, tags, releases).
- **File sizes and SHA-256 of the d3 and pixi.js files** came from the jsDelivr metadata API, which is third-party metadata, to be checked against the npm tarballs when they are fetched.
- **Advisories:** OSV for every name and version in the lockfile, with a positive control, and the GitHub advisory API for the same list.
- **Everything read from the packages was treated as untrusted text.** A comment that says something is safe is not evidence.

**Notation.** Line numbers are at the commits above. `Q/` is the Quartz repository at `2ec28ddd04984d4827b5e1718a9d85f20eced38a`; `G/` is the `quartz-community/graph` repository at `ef69a568ad249b9544b496281d038a886b8d1e2a`; a plugin's name followed by a path is that plugin's repository at its `gitHead`.

## Verdict

**Pass with conditions** for the stated use, under every condition below.

| Component | Pin | Verdict |
|---|---|---|
| Quartz 5.1.0 core | Commit `2ec28ddd…` (tag object `8b587c67…`); its `package-lock.json`, installed with `npm ci --ignore-scripts` | **Pass with conditions** |
| Plugins: content-page 1.0.3, tag-page 1.0.5, tag-list 1.0.3, backlinks 1.0.3, search 1.0.3, github-flavored-markdown 2.1.1 | Lockfile versions and hashes | **Pass with conditions** |
| `@quartz-community/graph` 1.0.3 | `sha512-qfOiUpWUoZs/n…` (lockfile) | **Fail as published** (it loads code from jsDelivr at floating versions). **Pass with conditions** with the patch in section 4 |
| d3 7.9.0 and pixi.js 8.22.0, vendored for the graph | Files and hashes in section 4.4 | **Pass with conditions**, served from the site only |
| The default configuration, `quartz.config.default.yaml` | none | **Fail for this use** (section 6) |
| Mermaid through the default renderer of obsidian-flavored-markdown | Mermaid 11.4.0 from cdnjs | **Fail** (section 7) |
| Git, `owner/repo` or local plugin sources; `quartz plugin` commands; the npm scripts `install-plugins` and `build`; npx quartz build; `--serve` | none | **Not covered** in CI: they fetch or install code at build time (sections 2.4, 8) |

**The main risks.**

1. **The default site loads code and fonts from other parties, at floating versions, with no integrity hash.**
   - The graph loads `d3@7` and `pixi.js@8` from jsDelivr on every page (`G/src/components/scripts/graph.inline.ts:34-37`).
   - Mermaid 11.4.0 comes from cdnjs with `securityLevel: "loose"`. That version has 9 OSV advisories, two of them XSS (section 7).
   - KaTeX, Plausible analytics and Google Fonts are on by default too.
   - Every page opens a connection to cdnjs that no setting turns off (`Q/quartz/components/Head.tsx:60`).
2. **A plugin source that is not an npm name makes the build fetch and run code from Git.** The build clones the repository, runs its npm install and build scripts, and can install with install scripts on (section 2.4). A lockfile pin that fails to check out falls back to the branch tip with only a warning (`Q/quartz/plugins/loader/gitLoader.ts:87-101`).
3. **One active maintainer, with no review and fresh releases.**
   - In the six months before the review, one maintainer wrote 267 of 304 commits on `v5`, and merged the last 20 pull requests, 17 of them his own, none with a review.
   - v5.1.0 was two days old, and all 46 plugin packages were republished on 2026-11-08 and 09.
   - 78 packages in the lockfile were published in the 30 days before; 23 of those are in what the build imports and have no provenance (section 5.4).
   - There is no security policy, and the security fixes in 5.1.0 shipped without advisories.
4. **npx quartz build, the documented command, installs the project into npm's cache without asking.** npm 11 matches the root package's own `bin` and reifies the project directory into npm's `_npx` cache first (section 8). Running `bootstrap-cli.mjs` with Node directly avoids it.

## Conditions

1. **Pin.**
   - Quartz is the tree of commit `2ec28ddd04984d4827b5e1718a9d85f20eced38a`, checked by commit and tree hash.
   - The install is `npm ci --ignore-scripts --no-audit --no-fund` from the tag's `package-lock.json`, with neither `--omit=dev` (esbuild is a devDependency the build imports) nor `--omit=optional` (the native binaries are optional packages).
   - A tarball audit of the lockfile runs once, before the first install, in a place that holds no credential (this review could not, because it downloads tarballs).
   - Any change to the lockfile is a new review of the diff.
2. **Plugins.**
   - `quartz.config.yaml` enables exactly the seven plugins of section 3.2.
   - Every `source` matches `^@quartz-community/(content-page|tag-page|tag-list|backlinks|search|graph|github-flavored-markdown)$`.
   - `quartz.ts` is the stock 201-byte file, with no `externalPlugins`.
   - There is no `quartz.lock.json`, and no `.quartz/` directory exists before the build. A gate checks all of this.
3. **Configuration.**
   - `configuration.analytics: null`.
   - `configuration.theme.fontOrigin: local` and `cdnCaching: false`.
   - `baseUrl` is the site's own host.
   - Layout groups are not used (they emit style attributes, section 6.2).
4. **The graph plugin is patched** as in section 4. It loads the vendored d3 7.9.0, pixi.js 8.22.0 and the unsafe-eval package of pixi.js from `static/vendor/`. The file's hash is checked before and after the patch.
5. **Two core edits in the kit.**
   - The line `Q/quartz/components/Head.tsx:60` (the cdnjs preconnect) is deleted.
   - The folder `Q/quartz/static/giscus/` (CSS with GitHub image URLs, copied into every build by `Q/quartz/plugins/emitters/static.ts:7-21`) is deleted.
6. **Build command.**
   - The build is `CI=true` and `quartz/bootstrap-cli.mjs build` run by Node with `-d` the content and `-o public`; never npx, an npm script, `--serve`, `--watch` or `quartz plugin`.
   - `CI` makes plugin load failures and version mismatches fail the build (`Q/quartz/cli/compat.js:71-89`). `QUARTZ_ALLOW_BROKEN_PLUGINS` and `QUARTZ_ALLOW_INCOMPATIBLE_PLUGINS` are unset.
   - `-o` points at a fresh, empty directory: the build deletes everything in it first (`Q/quartz/build.ts:138-148`).
7. **Isolation.**
   - The job has `permissions: {}`, no secrets and no environment.
   - The build step runs with no network; the install happens in an earlier step.
   - The job sees only the exported public tree and the kit.
8. **Content gate:** frontmatter key allowlist, no `permalink` or aliases, tag pattern, no `..` and no leading `/`, raw HTML escaped, remote images dropped.
9. **An output gate and a page policy, after the build.**
   - The output gate rejects any reference outside the site's own origin.
   - Every page gets the policy of section 6.3 as the first element of its head, with the SHA-256 of that page's inline scripts.
10. **No Mermaid for now.** obsidian-flavored-markdown stays off. Diagrams through Pele need their own review first (section 7).

Four more conditions came from the independent verification below:

11. **Both graph dist files are patched.** `dist/index.js` and `dist/components/index.js` of `@quartz-community/graph` 1.0.3 are byte-identical and both hold the jsDelivr URLs. Both are patched, and both hashes checked before and after.
12. **The pixi.js transcoder URLs.** The vendored `pixi.min.js` contains floating jsDelivr URLs under `pixi.js/transcoders/` for KTX and Basis textures. The graph never reaches them, but they fail the output gate. Either they are stripped, or the gate exempts them only inside the vendored file identified by its hash. `worker-src 'none'` stays in the page policy.
13. **A stricter content gate.**
    - The frontmatter opening line is exactly `---`: Quartz's parser also honours `---toml` and `---json`, which a YAML-only gate would not see.
    - The tag rule applies to the `tag` key as well as `tags`.
    - The plugin gate rejects any `source` that is not a string.
14. **External link icons.** Quartz's default `externalLinkIcon: true` puts a style attribute on every external link, and records link to their sources. `externalLinkIcon: false` is preferred; otherwise `style-src-attr 'unsafe-inline'` stays in the page policy.

Optional, from the same verification: `ESBUILD_BINARY_PATH` stays unset, and a check after the build shows that nothing outside `-o` and `quartz/.quartz-cache` changed.

## Independent verification

An independent reviewer checked this review on 2026-11-11, reading sources only, with nothing installed or run, and recommended it for the stated use **with conditions 11 to 14 added**. Per item:

| Claim | Result |
|---|---|
| Outside calls | Confirmed for all 198 core source files and the dist files of the seven plugins. Missed: the pixi.js transcoder URLs (condition 12) |
| Graph patch | Partly confirmed. `'unsafe-eval'` is not needed: the unsafe-eval package covers the `new Function` sites of pixi.js that the graph uses, and d3's only one is in CSV parsing, which the graph does not call. Missed: the second identical dist file (condition 11) |
| A strict page policy | Feasible with script hashes. Missed: `externalLinkIcon` (condition 14) |
| Build-time risks | Confirmed. esbuild works without its install script; only enabled non-npm plugin sources are installed; the npx finding holds |
| Five sampled facts | All confirmed: the lockfile counts, zero advisories, the nine advisories of Mermaid 11.4.0, the sizes and hashes of the vendored files, the contents of the graph package |

## 1. Trust signals

| Signal | Finding |
|---|---|
| Repository | Created 2021-07-18. MIT, 13,573 stars, 4,139 forks, 66 open issues. The default branch is `v5`, last pushed 2026-11-10. Owned by a personal account (from 2016) |
| People | All-time contributors: the repository owner 834 commits, the active maintainer 478, dependabot 176, a third maintainer 68. Since 2026-05-11 on `v5`: 304 commits, 267 by the active maintainer. The owner's last commit on `v5` is from 2026-08-18. 129 commits landed in the first ten days of November |
| Review | The last 20 merged pull requests were all merged by the active maintainer, 17 of them his own. None has a review (an empty `reviewDecision`, no review records). Branch protection is not visible. **Bus factor: one active maintainer** |
| Signing | 282 of the 304 recent commits show as verified; GitHub signs web merges. The release commit `2ec28ddd` ("Merge pull request #2598 … chore: release Quartz") is GitHub-signed. Tag `v5.1.0` is an **unsigned** annotated tag object, `8b587c67…`, made by the active maintainer at 22:52:57Z |
| Release | The GitHub release v5.1.0 was published 2026-11-09T22:53:02Z by the Actions bot (`Q/.github/workflows/release.yaml:45-67`). It has no assets. **Quartz is not published to npm** (`release.yaml:3-7`): it is used as a Git checkout, so it has no npm provenance |
| Release history | GitHub releases: v3 (2022-01), v3.2, v3.3, v4.0.8 (2023-08-21) and v5.1.0. Tags v4.1.0 to v4.5.2 have no release; v4.5.2 is from 2025-09-21. `v5.0.0` is only a tag, on the commit "feat(v5): add plugin system (#2295)" of 2026-03-14. **v5.1.0 is the first v5 release, two days before this review** |
| v5 against v4 | A rewrite: 500 commits from v4.5.2 to v5.1.0. Features moved into more than 40 separately published `@quartz-community/*` plugins, whose repositories were created in February 2026. Configuration moved to `quartz.config.yaml`, and a loader can install plugins from npm, Git or a local path. v4.5.2 bundled `d3` ^7.9.0 and `pixi.js` ^8.13.1 from npm into the site script; v5 loads both from jsDelivr when the page opens (`G/README.md:120`). The cdnjs preconnect was already in v4 |
| Plugin organisation | `quartz-community`, created 2024-12-19: 63 public repositories, no public members, not verified. Plugin repositories have 0 to 9 stars. The npm maintainers of the plugins are two of the maintainers above |
| Plugin provenance | All 46 `@quartz-community/*` and `@quartz-themes/*` packages in the lockfile were published by GitHub Actions with an SLSA provenance attestation. For `graph` 1.0.3 the attestation names `quartz-community/graph`, commit `ef69a568…`, workflow `.github/workflows/release.yml` on `refs/heads/main`, a GitHub-hosted runner. Its subject digest begins `a9f3a252…`, which matches the lockfile's sha512. Signatures were not verified. The release jobs run an npm install and use actions by tag (`G/.github/workflows/release.yml:26-35`) |
| Security process | No `SECURITY.md` (community profile `security: null`). Private vulnerability reporting is **disabled**. The repository has no advisories. 5.1.0 fixed frontmatter that could run JavaScript during a build (changeset b2da325), and shell commands built from plugin sources in `quartz plugin` commands (8eae6a1, issue #2571 of the upstream repository, still open). **Neither has an advisory** |
| Known advisories | None in OSV or GitHub for Quartz or any `@quartz-community/*` package |

## 2. Build-time behaviour at v5.1.0

### 2.1 What runs

The build entry point `quartz/bootstrap-cli.mjs build` runs this chain:

1. **`Q/quartz/bootstrap-cli.mjs`** checks for Node 22 or later. Its imports load `handlers.js` and `plugin-git-handlers.js` statically: yargs, esbuild, esbuild-sass-plugin, chokidar, ws, serve-handler, @clack/prompts and the rest.
2. **`handleBuild`** (`Q/quartz/cli/handlers.js:327-618`) runs `git` to describe the checkout (`:338`, through `Q/quartz/cli/compat.js:103-134`); it bundles `Q/quartz/build.ts` with esbuild into `quartz/.quartz-cache/transpiled-build.mjs` (`:343-407`) and imports that file (`:450`).
3. **`build.ts` imports `Q/quartz.ts`**, which runs `loadQuartzConfig()` (`Q/quartz/plugins/loader/config-loader.ts:358-`): it reads `quartz.config.yaml`, installs Git and local plugin sources (`:410-428`, see 2.4), and imports each npm plugin from `node_modules` (`:282-286`).
4. **The build** empties the output directory (`Q/quartz/build.ts:138-148`), globs the content, and parses Markdown, in-process for up to 128 files and otherwise in up to four worker threads (`Q/quartz/processors/parse.ts:183-208`); remark and rehype run with `allowDangerousHtml: true` (`:50`).
5. **The emitters run.** The component resources are minified with lightningcss and esbuild (`Q/quartz/plugins/emitters/componentResources.ts`).

### 2.2 Network calls at build time

| Call | Where | When | With the conditions |
|---|---|---|---|
| Google Fonts CSS, then every font file it names | `Q/quartz/plugins/emitters/componentResources.ts:309-350` | `theme.fontOrigin: googleFonts` **and** `cdnCaching: false`. The default (`cdnCaching: true`) links the fonts at run time instead (section 6) | Off: `fontOrigin: local` |
| A shallow git clone, a git fetch, an npm install, the plugin's npm build script, an npm prune, and an npm install without saving | `gitLoader.ts`, from `config-loader.ts:410-428` | Any plugin source that is not a scoped npm name (2.4) | Off: npm sources only, gated |
| Google Fonts for social images | og-image `src/emitter.tsx:185-247` (a cache in `quartz/.quartz-cache/fonts`, `:191`) | og-image on (the default) | Off: the plugin is off |
| Google Fonts CSS and files | quartz-fonts `src/emitter.ts:21-58` | quartz-fonts with `fontOrigin: selfHosted` | Off: the plugin is off |
| A tweet oEmbed from publish.twitter.com, whose returned HTML is parsed into the page | rehype-obsidian `src/lib/tweet-embed.ts:51-62` | obsidian-flavored-markdown on (the default) and a tweet link in the content | Off: the plugin is off |
| A CSL locale from raw.githubusercontent.com | citations `src/transformer.ts:48` (fetched by rehype-citation, unverified) | citations on (off by default) | Off |
| An npm install of a `@quartz-themes` theme through a shell | @quartz-themes/core `src/registry.ts:52-64`, `:91` | The theme plugin on and the theme package missing (off by default) | Off |
| An `isomorphic-git` fetch | `gitLoader.ts:797-841` | `quartz plugin` update commands only | Not run |

**With the conditions, the code read makes no network call during the build.** That stays unverified until the build runs with networking off (section 8).

### 2.3 Processes

- **esbuild** runs as a child process, the Go binary from `@esbuild/linux-x64` 0.28.2, for the bundle and for each minify (`handlers.js:343-407`, `componentResources.ts:84-88`). Quartz stops it on errors (`handlers.js:432`).
- **`git`** runs through `execFileSync` with argument arrays, a 3-second timeout and its output ignored on failure: `describe`, `rev-parse`, `status` and `config --get` (`compat.js:103-134`).
- **`git` and `npm` in plugin installs** use argument arrays with validated refs, URLs and package names (`Q/quartz/cli/subprocess.js:23-136`). On Windows npm goes through `cmd.exe` with an allowlist of characters (`:107-121`).
- **Worker threads**, not processes, when there are more than 128 Markdown files (`parse.ts:204-208`).
- **Native modules loaded:** lightningcss (`lightningcss-linux-x64-gnu` 1.33.0) and esbuild. sharp, @napi-rs/simple-git and the typst compiler are installed but loaded only by plugins that stay off.
- **Not on the build path:** `--serve` starts an HTTP server and a WebSocket server (`handlers.js:458-593`). The TUI spawns `bun` (`bootstrap-cli.mjs:35-75`).

### 2.4 The plugin loader and `install-plugins`

- **How a source is read.** `parsePluginSource` (`gitLoader.ts:134-225`):
  - a source that starts with `@` and contains `/` and no `:` is an npm package (`:200-208`);
  - `./`, `../`, `/` and drive letters are local paths (`:107-123`);
  - `github:`, `git+`, `https://` and **any bare `owner/repo`** become a GitHub or Git URL (`:169-219`). So a typo such as `quartz-community/graph`, without the `@`, is a GitHub clone.
- **At build time, every non-npm source is installed** by `installPlugin` (`config-loader.ts:410-428`, `gitLoader.ts:521-652`):
  1. it clones with the system `git` (`:73-84`, `:627`, `:640`);
  2. it checks out the commit pinned in `quartz.lock.json`, and **if that fails it keeps the tip with only a warning** (`:87-101`);
  3. unless `dist/` is committed, it runs an npm install with scripts off and legacy peer dependencies, and then **the plugin's own npm build script, which runs the plugin's own code** (`:464-510`);
  4. it runs an npm prune;
  5. for plugins that declare `quartz.requiresInstall`, it runs **an npm install of their peer dependencies in the Quartz root, without saving and with install scripts on** (`:236-259`, `:265-342`).
- **Existing installs are trusted.** An existing `.quartz/plugins/` entry with a Git `HEAD` is reused without a check of its commit or contents (`:583-605`), so a cached or pre-seeded directory is trusted.
- **The resolver does the same** for Git sources (`Q/quartz/plugins/loader/index.ts:102-112`, `:163-173`).
- **The npm script `install-plugins`, which `prebuild` runs** (`Q/package.json:21-22`), imports `quartz.js`, then installs every Git source and regenerates `.quartz/plugins/index.ts` (`Q/quartz/plugins/loader/install-plugins.ts:32-91`). The stock `quartz.ts` does not import that index, so a YAML-only build does not need this step.
- **How it is prevented:** the npm-only source gate of condition 2, no `.quartz/` directory, no `quartz.lock.json`, and never running `install-plugins` or `quartz plugin`.

### 2.5 File writes outside the output folder

| Path | Written by | When |
|---|---|---|
| `quartz/.quartz-cache/transpiled-build.mjs` and `.map` | `handlers.js:343-356` (`Q/quartz/cli/constants.js:13`) | Every build |
| `quartz/.quartz-cache/transpiled-worker.mjs` and `.map` | `parse.ts:66-96` | More than 128 Markdown files |
| Every entry inside `-o` is deleted first | `build.ts:138-148` | Every build |
| `.quartz/plugins/*`, `node_modules` (an install without saving), the plugin index | `gitLoader.ts` | Git or local sources only |
| `quartz/.quartz-cache/fonts/*` | og-image `src/emitter.tsx:191`, `:244-246` | og-image on |

Plugin assets are kept inside `static/plugins/` by a check (`Q/quartz/plugins/emitters/staticAssets.ts:12-19`).

## 3. Plugins

### 3.1 The default configuration

`Q/quartz.config.default.yaml`, plugin by plugin. "Build" and "Run time" mean network requests. Each plugin bundles its own dependencies into `dist/` (section 5.5).

| Plugin (version) | Default | What it does | Build-time network | Run-time network |
|---|---|---|---|---|
| created-modified-date 1.0.3 | on | Dates from frontmatter, `git` (native @napi-rs/simple-git) or the file system | None found | None |
| syntax-highlighting 1.0.3 | on | Shiki through rehype-pretty-code; a copy button | None found | None |
| github-flavored-markdown 2.1.1 | on | remark-gfm, SmartyPants, heading ids and anchors | None found | None |
| obsidian-flavored-markdown 2.1.3 | on | Wikilinks, callouts, embeds, Mermaid; **adds rehype-raw, so raw HTML renders** (`src/transformer.ts:697`) | A tweet oEmbed (2.2) | Mermaid 11.4.0 from cdnjs; YouTube iframes; remote video (section 6) |
| table-of-contents 1.0.3 | on | Table of contents | None found | None |
| description 1.0.2 | on | Page descriptions | None found | None |
| latex 1.0.2 | on | KaTeX rendering (bundled) | None found | KaTeX CSS and `copy-tex.min.js` from jsDelivr, on every page (`src/transformer.ts:69-82`) |
| citations 1.0.1 | off | Citations | A CSL locale (2.2) | Unverified |
| ox-hugo 1.0.1 | off | ox-hugo syntax | None found | None |
| roam 1.1.0 | off | Roam syntax | None found | YouTube iframes (`src/transformer.ts:72`) |
| quartz-fonts 1.0.2 | on | Font variables; **its default `fontOrigin` is `googleFonts`** (`src/transformer.ts:21-24`) | Only in `selfHosted` mode | Google Fonts preconnects and stylesheet (`:185-193`, `:219-220`) |
| @quartz-themes/core 2.0.1 | off | Themes | An npm install through a shell (2.2) | Fonts from unpkg.com (`src/composer.ts:65`) |
| explicit-publish 1.1.0 | off | A publish filter | None found | None |
| alias-redirects 1.0.3 | on | Redirect pages for aliases (meta refresh) | None found | None |
| favicon 1.0.1 | on | Favicons with sharp | None found | None |
| og-image 1.1.1 | on | Social images with satori and sharp | Google Fonts (2.2) | None |
| cname 1.0.1 | on | Writes `CNAME` | None | None |
| canvas-page 1.0.3 | on | JSON Canvas pages | None found | None |
| content-page 1.0.3 | on | Renders Markdown pages | None found | None |
| folder-page 1.0.4 | on | Folder listings | None found | None |
| tag-page 1.0.5 | on | Tag pages | None found | None |
| explorer 1.0.3 | on | A file tree. **Runs `new Function` on serialised sort, filter and map functions** (`src/components/scripts/explorer.inline.ts:138-153`) | None found | None |
| graph 1.0.3 | on | The link graph (section 4) | None | d3@7 and pixi.js@8 from jsDelivr |
| search 1.0.3 | on | FlexSearch (bundled) over `contentIndex.json`; escapes text before `innerHTML` (`src/components/scripts/search.inline.ts:689`, `:741`, `:778`) | None | A same-origin fetch of pages (`:112-129`) |
| backlinks 1.0.3 | on | Backlinks | None found | None |
| article-title 1.0.2 | on | The title | None found | None |
| content-meta 1.0.2 | on | Date and reading time | None found | None |
| tag-list 1.0.3 | off | Tags on a page | None found | None |
| page-title 1.0.2 | on | The site title | None found | None |
| darkmode 1.0.2 | on | A theme toggle | None found | None |
| reader-mode 1.0.2 | on | Reader mode | None found | None |
| breadcrumbs 1.0.3 | on | Breadcrumbs | None found | None |
| comments 1.0.2 | off | giscus | None | The giscus.app script, iframe and CSS (`src/components/scripts/comments.inline.ts:20`, `:40-42`, `:78-79`) |
| footer 1.1.1 | on | Footer links (to the Quartz site, GitHub and Discord) | None | Links only |
| recent-notes 1.0.3 | off | Recent notes | None found | None |
| spacer 1.0.2 | on | A layout spacer | None | None |
| bases-page 1.2.1 | on | Obsidian Bases pages | None found | None |
| note-properties 1.1.4 | on | A properties view | None found | None |
| unlisted-pages 1.1.0 | on | Unlisted pages | None found | None |
| encrypted-pages 1.1.1 | on | Client-side page decryption | None found | A same-origin fetch |
| stacked-pages 1.0.3 | off | Stacked pages | None found | None |

"None found" means that a search of the plugin's `src/` for `fetch(`, `XMLHttpRequest`, `http(s)://` hosts, `child_process`, `new Function`, `eval(` and injected script elements found nothing, apart from the lines cited. The bundled `dist/` was not read.

### 3.2 The smallest set for this site

| Need | Provided by | Notes |
|---|---|---|
| Markdown pages with frontmatter | The built-in `configuration.frontmatter` and **content-page 1.0.3** | YAML is parsed with `JSON_SCHEMA`; JavaScript frontmatter is refused (`Q/quartz/plugins/builtins/frontmatter.ts:135-166`) |
| Tables, autolinks, heading ids | **github-flavored-markdown 2.1.1** | No rehype-raw: raw HTML stays out of pages (section 6.2) |
| Links | The built-in `configuration.links` | Links inside frontmatter values also count as outgoing links (`frontmatter.ts:210-216`, `Q/quartz/plugins/builtins/links.ts:215-223`), so the records' `links:` and `sources:` fields become graph edges when written as wikilinks or Markdown links |
| Backlinks | **backlinks 1.0.3** | |
| Content index | The built-in `configuration.contentIndex` | `static/contentIndex.json`, `sitemap.xml`, RSS |
| Search | **search 1.0.3** | A layout without a group |
| Tags | **tag-page 1.0.5** (tag pages) and **tag-list 1.0.3** (tags on a page) | |
| Graph | **graph 1.0.3, patched** (section 4) | |

The built-in drafts filter stays on. Everything else is off. page-title and article-title had no network calls in their source and may be added for looks; that is still a configuration change, which condition 2 must then allow.

```yaml
configuration:
  pageTitle: "the site title"
  enableSPA: true
  enablePopovers: true
  analytics: null
  locale: en-US
  baseUrl: "the site host"
  ignorePatterns: [private, templates, .obsidian]
  publishAssets: referenced
  theme:
    fontOrigin: local
    cdnCaching: false
    typography: { header: system-ui, body: system-ui, code: ui-monospace }
    colors: { … }   # as in quartz.config.default.yaml
plugins:
  - { source: "@quartz-community/github-flavored-markdown", enabled: true, order: 30 }
  - { source: "@quartz-community/content-page", enabled: true }
  - { source: "@quartz-community/tag-page", enabled: true }
  - { source: "@quartz-community/tag-list", enabled: true, layout: { position: beforeBody, priority: 30 } }
  - { source: "@quartz-community/backlinks", enabled: true, layout: { position: right, priority: 50 } }
  - { source: "@quartz-community/search", enabled: true, layout: { position: left, priority: 20 } }
  - { source: "@quartz-community/graph", enabled: true, layout: { position: right, priority: 10 } }
```

This is a sketch from the schema (`Q/quartz/plugins/quartz-plugins.schema.json`), not built at review time.

## 4. `@quartz-community/graph` 1.0.3

### 4.1 What it is

- **The package:** 13 files, 155,158 bytes unpacked, MIT, published 2026-11-09 with provenance from `ef69a568` (section 1).
- **Dependencies:** `@quartz-community/types` and `utils` (`G/package.json:66-69`), which tsup bundles into `dist/` (`G/tsup.config.ts:72-81`); only Preact, vfile, unified and the Quartz package itself stay external.
- **No d3 or pixi.js** in its dependencies or in Quartz's lockfile.
- **The component** (`G/src/components/Graph.tsx:66-114`) renders two containers, each holding the options as JSON in `data-cfg`, and attaches `graph.inline.ts` as its `afterDOMLoaded` script (`:110-111`).
- **That script is made a string at the plugin's build** by esbuild, with http and https addresses left external (`G/tsup.config.ts:16-41`).
- **Quartz writes the script to `static/scripts/` and imports it on every page**, whether or not the page shows a graph (`Q/quartz/plugins/emitters/componentResources.ts:386-415`).

### 4.2 What the script does

- **It loads the libraries** (`G/src/components/scripts/graph.inline.ts:21-52`): it inserts a script element with `crossOrigin = "anonymous"` for each of `cdn.jsdelivr.net/npm/d3@7/dist/d3.min.js` and `cdn.jsdelivr.net/npm/pixi.js@8/dist/pixi.js` (the unminified build). Both versions float, with no `integrity`, and it runs at once, on every page. At review time the ranges resolved to the newest 7.x and 8.x on npm: d3 7.9.2, published 2026-11-03, and pixi.js 8.22.0 (how jsDelivr resolves and caches them is unverified).
- **It uses them as globals,** `window.d3` and `window.PIXI` (`:54-61`).
- **It reads data** from Quartz's inline `fetchData` promise, which is `contentIndex.json`. Edges are page links plus tag links (`:115-156`).
- **It draws** with PixiJS on a WebGL canvas (`:230-241`); the force layout, drag and zoom come from d3.
- **Labels are `PIXI.Text`, drawn on the canvas** (`:396-404`). No `innerHTML` is used, so a hostile title cannot add markup.
- **It navigates** with `window.location.href = resolveBasePath(id)` on click (`:515-518`, `:533-536`). Ctrl or Cmd with G opens the global graph (`:774-777`).
- **It stores the visited pages** in `localStorage["graph-visited"]` (`:63-73`) and never sends them.

### 4.3 The patch

**Versions.**

- **d3 7.9.0** (2024-03-12), not 7.9.2. 7.9.1 and 7.9.2 came out on 2026-11-03, 8 days before the review, after a gap of two and a half years, and changed the build (pnpm, trusted publishing, a new ESM bundle). 7.9.2 also reverted a d3-delaunay fix. The graph uses only forces, drag, zoom and selection, which these releases did not change. 7.9.0 has no provenance, so its pin is the registry hash.
- **pixi.js 8.22.0** (2026-10-01, with provenance), what `pixi.js@8` served at review time.

**Why pixi.js needs a third file.** PixiJS 8 builds functions with `new Function` and refuses to start where that is blocked ("Current environment does not allow unsafe-eval, please use pixi.js/unsafe-eval module", pixijs `src/rendering/renderers/shared/system/AbstractRenderer.ts:651-658`). Its `unsafe-eval` package replaces those functions (`src/unsafe-eval/init.ts`). The plugin bundle is an IIFE that extends the global `PIXI` (`.configs/rollup.config.mjs:155-217`), so it must run after `pixi.min.js`. Without it the page policy would need `'unsafe-eval'`.

**Change 1: `G/src/components/scripts/graph.inline.ts`, lines 34 to 37.** The two `loadScript` calls for the jsDelivr d3 and pixi.js addresses are replaced by calls that load `vendor/d3-7.9.0.min.js`, then `vendor/pixi-8.22.0.min.js` followed by `vendor/pixi-unsafe-eval-8.22.0.min.js`, each resolved with `new URL(…, window.quartzStaticUrl)`. `window.quartzStaticUrl` is set before any component script runs, by the inline head script of Quartz 5.1 (`Q/quartz/components/renderPage.tsx:102-104`), and works under a base path. Nothing else in the plugin changes.

**Change 2: three new files** in the kit's Quartz tree, at `quartz/static/vendor/`. The Static emitter copies them to `static/vendor/` on every build (`Q/quartz/plugins/emitters/static.ts:7-21`). Each LICENSE goes next to its library.

**Applying it.** The script lives in `dist/components/index.js` as a minified string. There are two ways:

- **Rebuild** the plugin from the patched source with tsup, which needs the plugin's own development toolchain (tsup, esbuild, sass), not reviewed here.
- **Edit the published file** and keep it in the kit with its diff against 1.0.3: after `npm ci`, the original file's SHA-256 is checked, the file replaced, and the new one checked. With the site at its host's root, an equivalent edit replaces only the two URL strings: the d3 address becomes `/static/vendor/d3-7.9.0.min.js`, and the pixi.js address becomes `/static/vendor/pixi-8.22.0-csp.min.js`, a file made of `pixi.min.js`, a newline, then `unsafe-eval.min.js`.

The layout of the minified string was not read. Whichever route is taken, the hashes of the patched file and of every vendored file are recorded in the kit.

### 4.4 The vendored files

| File in `quartz/static/vendor/` | From | Bytes | SHA-256 | Licence |
|---|---|---|---|---|
| `d3-7.9.0.min.js` | `d3@7.9.0` `dist/d3.min.js` (UMD, global `d3`) | 279,706 | `f2094bbf6141b359722c4fe454eb6c4b0f0e42cc10cc7af921fc158fceb86539` | ISC (`LICENSE`, 731 bytes) |
| `pixi-8.22.0.min.js` | `pixi.js@8.22.0` `dist/pixi.min.js` (IIFE, global `PIXI`) | 840,663 | `06d9ef9823e743518793083c296d801e752db128cb1f519fbabe37e1259567ea` | MIT (`LICENSE`, 1,092 bytes) |
| `pixi-unsafe-eval-8.22.0.min.js` | `pixi.js@8.22.0` `dist/packages/unsafe-eval.min.js` | 15,751 | `80d5eabed0e1286e2f646b272687170d9211ecd1c901b3382c2d5274ba2c42a9` | MIT |

- **Tarballs:** `d3-7.9.0.tgz` `sha512-e1U46jVP+w7Iut8Jt8ri1YsPOvFpg46k+K8TpCb0P+zjCkjkPnV7WzfDJzMHy1LnA+wj5pLT1wjO901gLXeEhA==` (published by d3's author, no provenance). `pixi.js-8.22.0.tgz` `sha512-QbTANHMZ751MIjLiLSUSM8a7LNMWwMIf0KbRCqlW+SPS9hNLfSVS+cl1O2SEp9g1K/wyLzj/OJHv+1TUfiPr/w==` (GitHub Actions, SLSA provenance, gitHead `5b41ee37…`).
- **Sizes and SHA-256** came from jsDelivr's listing of the npm package, to be checked against the tarballs.
- **Payload:** 1,136,120 bytes in all, against about 2.75 MB from the CDN at review time (d3 7.9.2 at 280,622 bytes and the unminified `pixi.js` at 2,467,375 bytes).
- **Advisories:** none in OSV or GitHub for d3 7.9.0 or pixi.js 8.22.0, and none for the versions their lockfiles record for the libraries bundled inside them: 34 packages from d3's `yarn.lock` at `1f8dd3b9`, and the runtime dependencies of pixi.js from its `package-lock.json` at `5b41ee37`, for example `@xmldom/xmldom` 0.8.15 and `earcut` 3.0.2. That the published bundles were built from those lockfiles is unverified.
- **Source maps:** the trailing `sourceMappingURL` comment is deleted from each vendored file, or the `.map` files are shipped, so that nothing requests a missing file.

## 5. The lockfile

### 5.1 Origin and integrity

- **Size.** `package-lock.json` v3 at the tag has 509 packages, or 499 distinct name and version pairs.
- **Origin.** All 509 resolve to registry.npmjs.org, with a sha512 `integrity`. The registry's `dist.integrity` matches the lockfile for all 509 (a metadata check; tarballs not hashed).
- **Provenance.** 167 entries carry an npm provenance attestation, all 46 `@quartz-*` packages among them.

### 5.2 Install scripts

| Package | Version | Type | Script | What it does (source read) | With `--ignore-scripts` |
|---|---|---|---|---|---|
| esbuild | 0.28.2 | dev | `postinstall: node install.js` | Finds the binary in `@esbuild/` plus the platform. If that is missing, it tries an npm install of it, then downloads the tarball from registry.npmjs.org. It may replace `bin/esbuild` with the native binary, then runs `--version` (esbuild `lib/npm/node-install.ts:252-325`) | The JS API still finds `@esbuild/linux-x64` 0.28.2 through `require.resolve` (`lib/npm/node-platform.ts:116-139`), which is in the lockfile. **Not needed** |
| @parcel/watcher | 2.6.0 | optional (from `sass`) | `install: node scripts/build-from-source.js` | Runs `node-gyp rebuild` only if `npm_config_build_from_source` is `"true"`, otherwise nothing (`scripts/build-from-source.js:5-7`, at gitHead `b46c53fe`) | No change. The prebuilt `@parcel/watcher-linux-x64-glibc` is in the lockfile |
| fsevents | 2.3.3 | dev, optional (from `tsx`) | `install: node-gyp rebuild` (npm's default for a `binding.gyp`) | Compiles a macOS add-on | Not installed on Linux (`os: ["darwin"]`) |

No other entry has `hasInstallScript`. sharp 0.35.5, lightningcss 1.33.0, @napi-rs/simple-git 1.1.0 and the typst compiler ship prebuilt platform packages and have no install script.

### 5.3 Known advisories

- **OSV:** 0 hits for all 499 pairs, queried 2026-11-11. As a positive control, the same API returned GHSA-wq5f-xc86-pv6w for sharp 0.35.4, the version before the locked 0.35.5.
- **The GitHub advisory API:** two advisories for the same list, both **withdrawn**: GHSA-vfj7-8cjw-p6xm (braces 3.0.3, withdrawn 2026-10-23) and GHSA-hp3w-g68c-fv3c (sprintf-js 1.0.3, withdrawn 2026-10-22).
- **The versions Quartz upgraded to fix advisories are the ones locked:** sharp 0.35.5, toml 5.0.1, minimatch 11.0.5 (changeset 671ca49).

### 5.4 Published in the 30 days before 2026-11-11

78 distinct packages, 80 entries.

- **46 are the `@quartz-*` packages**, republished on 2026-11-08 and 09, all with provenance.
- **2 are dev-only:** @types/node 26.6.6 and @babel/runtime 7.29.13.
- **pele 1.13.0** (2026-10-31, provenance) is used only by obsidian-flavored-markdown.

The rest are below. "Build" means the package is in the dependency closure of what the minimal build imports (the lockfile graph, not a run-time trace).

| Published | Package | Build | Provenance | Note |
|---|---|---|---|---|
| 10-12 | toml 5.0.1 | yes | no | Quartz moved to 5 for advisories |
| 10-23 | ignore 7.0.14 | yes | no | via globby |
| 10-24 | unist-util-visit 5.2.0, unist-util-visit-parents 6.1.0 | yes | no | |
| 10-25 | hast-util-to-text 4.0.3 | no | no | via rehype-typst |
| 10-27 | preact-render-to-string 6.8.2 | yes | yes | |
| 10-29 | @types/estree 1.0.10 | yes | no | types only |
| 10-29 | entities 9.0.0 | yes | yes | |
| 10-29 | hast-util-from-parse5 8.0.4, hast-util-to-html 9.0.6 | yes | no | |
| 10-30 | hast-util-to-jsx-runtime 2.3.7, hastscript 9.0.3 | yes | no | |
| 10-30 | tslib 2.9.1 | yes | no | |
| 11-02 | semver 7.8.6 | yes | yes | |
| 11-03 | is-core-module 2.18.0, resolve 1.22.14 | yes | no | via esbuild-sass-plugin |
| 11-03 | mdast-util-mdx-jsx 3.2.1 | yes | no | |
| 11-05 | **@isaacs/nonrecursive-glob-match 1.1.0** | yes | no | **The package itself was created 2026-10-26.** Pulled in by minimatch 11.0.5, BlueOak-1.0.0 licence |
| 11-05 | **isomorphic-git 1.44.11** | yes | no | Imported at load by `gitLoader.ts:12-13`, so it loads in every build. 1.44.12 followed on 11-09 |
| 11-05 | minimatch 11.0.5 | yes | no | |
| 11-06 | hast-util-from-html 2.1.0, mdast-util-to-markdown 2.2.3, vfile-location 5.0.4, vfile-message 4.0.4 | yes | no | |
| 11-06 | serve-handler 6.1.8 | yes | yes | Imported, used only by `--serve` |
| 11-07 | parse5 8.1.1 | yes | no | |
| 11-07 | sass 1.108.1 | yes | yes | Compiles Quartz's SCSS in every build |
| 11-08 | ansi-regex 6.6.0 | yes | no | Three copies. ansi-regex 6.2.1 was a hijacked release in September 2025 (OSV MAL-2025-46966); this release is by its usual publisher |
| 11-08 | ws 8.22.2 | yes | no | Imported, used only by `--serve` |

**23 packages in the build's closure have no provenance and were less than 31 days old.** Their code was not read; the lockfile hash pins them. Re-pins wait and diff (section "Re-review if").

### 5.5 The plugins bundle their dependencies

tsup bundles each plugin's dependencies into its `dist/` (`noExternal: [/.*/]`, for example `G/tsup.config.ts:72`). So the libraries inside a plugin, such as FlexSearch in search, are **not in Quartz's lockfile**, and section 5.3 does not cover them.

For the seven plugins of the minimal set, plus `utils` and `types`, each plugin's own `package-lock.json` at its commit was queried in OSV.

- **Every hit is build or test tooling:** vitest 2.1.9, vite 5.4.21, esbuild 0.21.5 and 0.27.7 (the latter a Windows dev-server issue), js-yaml, brace-expansion, minimatch 9.0.9, nanoid, postcss, source-map-js and tinypool.
- **`utils` also lists `trim` 0.0.1 (GHSA-w5p7-h5w8-2hfq).** It comes from a dev dependency named `hast` at 0.0.2, an old package that is probably meant to be `@types/hast`.
- **None is a runtime library**, so none is expected in `dist/`. These affect the plugins' release jobs, not the site build. Whether `dist/` contains anything else was not checked.

## 6. What a built page loads

### 6.1 Third-party requests with the default configuration

| # | Request | Source | When | Setting that switches it off |
|---|---|---|---|---|
| 1 | `plausible.io/js/script.manual.js`, then a page-view event on every navigation | `Q/quartz/plugins/emitters/componentResources.ts:126-141`; the default `analytics: provider: plausible` (`Q/quartz.config.default.yaml:8-9`) | Every page | `configuration.analytics: null`. The same code has nine other providers (`:105-273`) |
| 2 | Google Fonts: 2 preconnects, 1 or 2 stylesheets, and the font files | `Q/quartz/components/Head.tsx:50-59`; the defaults `fontOrigin: googleFonts`, `cdnCaching: true` (`quartz.config.default.yaml:17-18`) | Every page | `configuration.theme.fontOrigin: local`. With `cdnCaching: false` the fonts are fetched at build time instead (2.2) |
| 3 | Google Fonts again: 2 preconnects and a stylesheet | quartz-fonts `src/transformer.ts:185-193`, `:219-220` | Every page | `@quartz-community/quartz-fonts` disabled, or its `fontOrigin: local` |
| 4 | A preconnect to cdnjs.cloudflare.com | `Q/quartz/components/Head.tsx:60` | Every page | **No setting.** The line is deleted (condition 5) |
| 5 | KaTeX 0.16.11 CSS and `copy-tex.min.js` from jsDelivr; the CSS's fonts probably load from there too (unverified) | latex `src/transformer.ts:69-82` | Every page | `@quartz-community/latex` disabled |
| 6 | `d3@7` and `pixi.js@8` from jsDelivr | `G/src/components/scripts/graph.inline.ts:34-37` | Every page | **No setting** but disabling the graph; it is patched (section 4) |
| 7 | Mermaid 11.4.0 ESM from cdnjs | obsidian-flavored-markdown `src/scripts/mermaid.inline.ts:52-59` | Pages with a `mermaid` fence | Its option `mermaid: false`, or the plugin off (section 7) |
| 8 | YouTube iframes | rehype-obsidian `src/lib/youtube-embed.ts:40-44`; on by default (`src/transformer.ts:144` of obsidian-flavored-markdown) | Content with YouTube links | `enableYouTubeEmbed: false`, or the plugin off |
| 9 | Remote video sources | obsidian-flavored-markdown `src/transformer.ts:607-623` | Image links to video files | `enableVideoEmbed: false`, or the plugin off |
| 10 | Remote images in Markdown | Core; no setting | Depends on the content | None in Quartz: the exporter drops them, and the page policy blocks them |
| 11 | CSS with GitHub image URLs at `static/giscus/light.css` and `dark.css` | `Q/quartz/static/giscus/*.css:94`, `:98`, copied by `static.ts` | In the output, loaded only with comments on | The folder is deleted (condition 5) |

Not requests, but absolute URLs in the output:

- `og:image` and `og:url` point at the site's base URL (`Head.tsx:35`, `:72-90`), and so do the sitemap and RSS, so `baseUrl` must be the site's host.
- The footer links to the Quartz site, GitHub and Discord.
- Off by default: comments (giscus) and @quartz-themes/core (fonts from unpkg.com).

**With the conditions, none of these remain** (from the code read).

### 6.2 Inline scripts and styles

| Kind | Where | Minimal set |
|---|---|---|
| An inline script in every page's head | `const fetchData = fetch(".../static/contentIndex.json")…; window.quartzStaticUrl = …` (`Q/quartz/components/renderPage.tsx:94-104`, `:120-125`). Its text holds the relative path to the site root, so **it differs by page depth** | Yes: one SHA-256 per depth |
| An inline script on the 404 page | It redirects case variants (`Q/quartz/components/pages/404.tsx:13-49`) | Yes: one more hash |
| Plugin inline JS and CSS (`externalResources`) | **Written to files in a production build** (`componentResources.ts:461-512`): component scripts become numbered script files under `static/scripts/`, imported by a hashed postscript file (`:386-415`) | No inline copies (from the code read) |
| The dev-server reload script | `Q/quartz/plugins/index.ts:28-43` | Only with `--serve`, not in CI |
| Style elements | A frame's CSS (`renderPage.tsx:380`), and style elements in content when raw HTML renders (`Q/quartz/util/jsx.tsx:20-23`) | None: the built-in frames have no CSS, and without rehype-raw raw HTML is dropped (hast-util-to-jsx-runtime 2.3.7 `lib/index.js:135-157` renders only element, root, text and MDX nodes) |
| Style attributes | Layout groups (`Q/quartz/components/Flex.tsx:29`, `:41`); darkmode's SVGs (`src/components/Darkmode.tsx:27`, `:42`); the SPA route announcer, set by script (`Q/quartz/components/scripts/spa.inline.ts:221-241`); probably Shiki's token colours (unverified) | Possible, from the route announcer with SPA on; the output is checked |
| `eval` and `new Function` | PixiJS without its unsafe-eval package (4.3); explorer (3.1); a speculation-rules script that the prefetcher inserts when SPA is off (`Q/quartz/components/scripts/prefetch.inline.ts:98-120`) | None with the patch, SPA on and explorer off |

Quartz core builds a script element from content only when the rehype-raw of obsidian-flavored-markdown has turned raw HTML into elements (`jsx.tsx:22-23`): one more reason it stays off.

### 6.3 The Content-Security-Policy this allows

```
default-src 'none';
script-src 'self' 'sha256-…' (the hash of this page's inline script);
style-src 'self';
style-src-attr 'unsafe-inline';
img-src 'self' data:;
font-src 'self';
connect-src 'self';
base-uri 'none';
form-action 'none';
object-src 'none';
frame-src 'none';
worker-src 'none'
```

- **`script-src`.** No `'unsafe-inline'` or `'unsafe-eval'` is needed. A post-build step adds each page's hashes. With SPA on, the router swaps in the body and the head elements without `data-persist` (`Q/quartz/components/scripts/spa.inline.ts:144-148`). The inline script carries `data-persist`, so the first page's copy stays and no other is inserted; the policy meta element gets the same attribute, so it is not swapped either.
- **`style-src-attr 'unsafe-inline'`** is only for style attributes, and is dropped if the built HTML has none (a search for style attributes, and a check that the route announcer stays hidden).
- **`img-src data:`** is for the callout icons in the core CSS (`Q/quartz/styles/callouts.scss:22-`).
- **`connect-src 'self'`** covers the content index, search, popovers, prefetching and SPA navigation, which all fetch same-origin.
- **Limits of a policy in a meta element.** It cannot set `frame-ancestors`, `sandbox` or reporting. A host that cannot add headers cannot add framing protection.

## 7. Mermaid

- **How and from where.** obsidian-flavored-markdown 2.1.3, on by default, has `mermaid: true` and `diagramRenderer: "mermaid"` by default (`src/transformer.ts:133-149`). It marks every mermaid fence (`:676-692`) and adds `mermaid.inline.ts` to every page (`:778-788`).
- **When it loads.** That script returns at once on a page with no `code.mermaid` node. Otherwise it imports `mermaid.esm.min.mjs` of Mermaid 11.4.0 from cdnjs (`src/scripts/mermaid.inline.ts:52-59`). The version is pinned, but there is no integrity: a dynamic `import()` cannot carry one.
- **How it renders.** Mermaid starts with `securityLevel: "loose"` (`:87-89`).
- **Mermaid 11.4.0 has 9 OSV advisories, all fixed by 11.16.1:**
  - XSS in sequence diagram labels, GHSA-7rqq-prvp-x9jh, fixed in 11.10.0;
  - XSS in the architecture diagram's `iconText`, GHSA-8gwm-58g9-j8pw, fixed in 11.10.0;
  - HTML injection through `classDef`, GHSA-ghcm-xqfw-q4vr;
  - CSS injection: GHSA-xcj9-5m2h-648r, GHSA-87f9-hvmw-gh4p, GHSA-6x64-9x62-f2gx;
  - denial of service: GHSA-6m6c-36f7-fhxh, GHSA-2v8p-3f2j-5mp7;
  - prototype pollution: GHSA-c4c3-pg64-4m4v.
- **Off for the first site.** obsidian-flavored-markdown stays off, as section 3.2 has it, and fences render as code. With the plugin on, `mermaid: false` turns it off.
- **A pinned copy from the site.** With `diagramRenderer: "pele"`:
  - the plugin ships Pele's ESM build from the installed `pele` 1.13.0 (in the lockfile, provenance, MIT, maintained by the Pele authors together with the active Quartz maintainer) to `static/plugins/obsidian-flavored-markdown/pele/` (`src/transformer.ts:93-100`, `:760-776`);
  - it imports `lazy.js` from there, same-origin, only on pages with a fence (`src/scripts/pele.inline.ts:19-31`, `:82`);
  - jsDelivr is only the fallback when that import fails, and the page policy blocks it; the fallback URL still appears in the output, so the output gate needs an exception for it or a one-line patch;
  - **not covered here.** It needs obsidian-flavored-markdown, which brings rehype-raw, embeds and a build-time tweet fetch (`enableYouTubeEmbed`, `enableTweetEmbed` and `enableVideoEmbed` set to `false`, and the content gate kept). Pele itself was not reviewed, including how it treats HTML in labels.
- **Vendoring Mermaid** means patching `mermaid.inline.ts:58` and shipping Mermaid 11.16.1 or later, which is a tree of ESM chunks. Not recommended.
- **Rendering at build time** is not something Quartz 5.1.0 does. It would need a headless browser in CI, which is a separate review (see the [Mermaid 12.3.0 review copy](mermaid-12-3-0.md)).

## 8. Build isolation

| Question | Answer from the code | Status |
|---|---|---|
| Does `npm ci --ignore-scripts` give a working build? | **Yes, expected** on Linux x64 (5.2): esbuild's JS API finds its platform binary without `postinstall`; the script of @parcel/watcher does nothing unless asked to build from source; fsevents is macOS-only. The root package has no install or prepare script | Unverified until run |
| Can the build run with no network after the install? | **Yes, expected** with the conditions: no network call is left on the path read (2.2). Quartz's `git` calls are local, and esbuild and lightningcss are local binaries | Unverified until run with networking off, for example in an empty network namespace or a container with no network |
| Which command? | The Node entry point `quartz/bootstrap-cli.mjs build` | |
| Why not npx quartz build? | In npm CLI 11.21.2, `workspaces/libnpmexec/lib/index.js`: when the local `package.json` has a `bin` named like the command, npx sets `yes = true` and queues the project directory for install (`:143-163`). A directory spec always counts as missing from the local tree (`:74-76`), so npx reifies it into its `_npx` cache with Arborist before running it (`:243-324`). That is an install step at build time. What it contacts was not traced | Avoided |
| Why not the npm build script? | `package.json` has no `build` script, and its `prebuild` would run `install-plugins` (2.4) | Avoided |
| What needs care | `.npmrc` sets `engine-strict=true` and `legacy-peer-deps=true`; Node 22 or later (`engines`; `.node-version` says 22.16.0); `CI=true`; a fresh `-o`; no `.quartz/` and no `quartz.lock.json` | |

## Residual risk

1. **One active maintainer and no review.** A compromised maintainer account could publish a Quartz commit and every plugin package. Pins stop that from arriving silently, and each re-pin rests on a review.
2. **Fresh code.** v5 was eight months old as a line and two days old as a release, and its plugins about nine months old. More bugs are likely to exist.
3. **Plugin `dist/` was not read.** The trust in plugin code rests on provenance (built by GitHub Actions from a named commit) and on reading that commit's source.
4. **Recent dependencies without provenance** load in every build (5.4). An OSV result of zero is not a code review.
5. **The build runs code from more than 300 packages** with the job's rights. Isolation (no secrets, no network, no permissions) bounds what that code can do.
6. **The patched graph is the kit's to maintain.** Upstream updates do not reach it, and every new graph version means redoing the patch.
7. **A policy in a meta element cannot stop framing** on a host that cannot add headers.

## Re-review if

- any version changes: Quartz, a plugin, the lockfile, d3 or pixi.js;
- another plugin, obsidian-flavored-markdown, Mermaid or Pele is wanted;
- a Git or local plugin source, `quartz plugin` commands, `--serve` or npx is wanted;
- the output gate finds a third-party reference, or the page policy needs a new source;
- a GHSA is published against Quartz, a plugin in use, d3 or pixi.js;
- the owner, the maintainers or the licence of Quartz change;
- there is no Quartz release for 6 months (by 2027-05-09).

Re-pins wait 14 days after a release unless it fixes an advisory; the lockfile is diffed, OSV queried, and the changed packages that load at build time reviewed again.

## Unverified at review time

- **Nothing was run:** `npm ci --ignore-scripts`, the offline build and the build with the minimal configuration; the graph patch, the concatenated pixi.js file, and PixiJS 8.22.0 working under the policy with its unsafe-eval package; whether PixiJS needs blob workers or data images for this graph; whether the route announcer and other style attributes appear.
- **Published package contents.** No tarball was downloaded: no plugin's `dist/`, the d3 and pixi.js bundles or the esbuild binary were read; the d3 and pixi.js file sizes and SHA-256 are jsDelivr's; lockfile integrity was compared only with the registry's metadata, not recomputed; which library versions are bundled in d3, pixi.js and the plugins is inferred from their lockfiles.
- **Provenance:** only the graph plugin's attestation payload was read, and no signature was verified.
- **The tarball audit** of the lockfile was not run, because it downloads tarballs.
- **Third-party behaviour not traced:** which network calls npx's Arborist step makes; what KaTeX's CSS loads; whether rehype-citation fetches the CSL locale; whether Shiki emits style attributes; what `sass` loads at build time; how jsDelivr resolves and caches `d3@7` and `pixi.js@8`.
- **Not visible:** branch protection on the Quartz repository; private members of `quartz-community`.
- **Pele 1.13.0** was not reviewed.
