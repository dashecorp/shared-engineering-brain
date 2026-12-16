# Security review: xterm.js 6.0.0 and node-pty 1.1.0 for a local browser terminal

A stripped public copy of a private security review dated 2026-12-10, written by the reviewer. It keeps the findings, the pins, the hashes and the conditions, in generic words. The machine, its paths, the people, the plan and the approval are left out.

**Scope.** A browser terminal on Windows: an interactive command-line program running in a real terminal in a browser tab, served by a small local server bound to the loopback address. Such a terminal needs two pieces of third-party code: a terminal emulator in the page (xterm.js) and a pseudo-terminal on the host (node-pty, over Windows ConPTY). This review covers those packages for that use and nothing else.

**How it was done.** The four tarballs were fetched with scripts off into a scratch folder, each `sha512` was checked against the registry, the install scripts of node-pty were read, and the Authenticode signatures of every Windows binary were checked. A second AI reviewer then did the line-by-line source review in a sealed, offline, read-only run. The findings that decide the verdict (the ConPTY default, the pipe security, the process launch) were then read again in the source. Nothing was installed or run.

## Packages

| Package | Version | Released | npm integrity (sha512, equal to the registry) |
|---|---|---|---|
| `@xterm/xterm` | 6.0.0 | 2025-12-22 | `sha512-TQwDdQGtwwDt+2cgKDLn0IRaSxYu1tSUjgKarSDkUM0ZNiSRXFpjxEsvc/Zgc5kq5omJ+V0a8/kIM2WD3sMOYg==` |
| `@xterm/addon-fit` | 0.11.0 | 2025-12-22 | `sha512-jYcgT6xtVYhnhgxh3QgYDnnNMYTcf8ElbxxFzX0IZo+vabQqSPAjC3c1wJrKB5E19VwQei89QCiZZP86DCPF7g==` |
| the `node-pty` package | 1.1.0 | 2025-12-22 | `sha512-20JqtutY6JPXTUnL0ij1uad7Qe1baT46lyolh2sSENDd4sTzKZ4nmAFkeAARDKwmlLjPx6XKRlwRUxwjOy+lUg==` |
| the `node-addon-api` package | 7.1.1 | a dependency of node-pty | `sha512-5m3bsyrjFWE1xf7nz7YXdN4udnVtXK6/Yfgn5qnahL6bCkf2yKt4k3nuTKAtT4r3IG8JNR2ncsIMdZuAzJjHQQ==` |

None of the four has npm provenance attestations. xterm.js is the terminal of a widely used code editor, and node-pty is published by the same vendor.

## Verdicts

| Package | Verdict | Why |
|---|---|---|
| `@xterm/xterm` 6.0.0 | **Pass with conditions** | No network, no `eval` or `new Function`, no OSC 52 clipboard handler, DOM rendering through `textContent`; the shipped bundles match their source maps. Terminal output can still create OSC 8 links whose target differs from the text, repaint the screen to fake a prompt, and fill the write queue |
| `@xterm/addon-fit` 0.11.0 | **Pass** | Measures the container and resizes. It uses a private xterm API, so it stays pinned with xterm 6.0.0 |
| the `node-pty` package 1.1.0 | **Pass with conditions, which the reviewed setup did not meet** | The JS makes no network use; `net` serves only Windows named-pipe IPC. But see findings 1 to 3; its prebuilt Windows add-ons were rejected |
| the `node-addon-api` package 7.1.1 | **Pass** | A header-only build dependency |

## Findings

| # | Severity | Where (package) | What | Effect for this use |
|---|---|---|---|---|
| 1 | High | `lib/utils.js:17-36`, `prebuilds/win32-x64/` (node-pty) | The add-ons Node loads (`conpty.node`, `conpty_console_list.node`, `pty.node`) and `winpty.dll` and `winpty-agent.exe` are **unsigned** prebuilt binaries (Authenticode `NotSigned`). Only `conpty.dll` and `OpenConsole.exe` carry the vendor's signature. There is no provenance attestation | Native code that cannot be tied to the reviewed source would run as the user. A source build needs the Visual Studio Build Tools (MSVC), which the reviewing machine did not have |
| 2 | Medium | `src/win/conpty.cc:136-159` (node-pty) | The ConPTY data pipes are named pipes (names starting with `conpty-`, one for input and one for output) created with a zero-initialised `SECURITY_ATTRIBUTES`, so the default security descriptor applies. The output relay (`lib/worker/conoutSocketWorker.js:9-20`) forwards to every client that connects | Another local process can read the terminal output, which may show secrets that the program or a tool prints. The browser token does not protect these pipes |
| 3 | Medium | `src/win/conpty.cc:275-287, 412-424` (node-pty) | It checks a resolved path, then calls `CreateProcessW(nullptr, commandLine, …)`, so Windows searches for the executable again | A bare program name can resolve to a different file than the one checked. It needs an absolute path |
| 4 | Medium | `lib/windowsTerminal.js:31-51` (node-pty) | By default the child inherits the server's whole environment | Any token the server or its panels hold would reach the program and every tool it runs. It needs an explicit environment |
| 5 | Medium | `src/common/InputHandler.ts:3008-3047`, `src/browser/OscLinkProvider.ts` (xterm.js) | OSC 8 lets output set a link target independent of its text. The default handler asks before opening HTTP(S) | A misleading link, or a request to a local service after a click. OSC 8 is switched off |
| 6 | Low | `src/common/InputHandler.ts`, `src/common/input/WriteBuffer.ts` (xterm.js) | Output can repaint, set the title, ask for terminal replies and flood the renderer | Trusted status stays in side panels, never inside the terminal; queues are bounded |
| 7 | Low | `scripts/prebuild.js`, `scripts/post-install.js` (node-pty) | The install scripts only check for a folder and copy the ConPTY pair; no download, no subprocess | None beyond finding 1 |

## Conditions for xterm.js

1. The two packages come from these exact tarballs (integrity above), installed by `npm ci --ignore-scripts` from a committed lockfile, or the two `lib/` files and `css/xterm.css` are vendored. They are served from the application's own server, never from a CDN.
2. Before any data is written, an OSC 8 handler that drops links is registered (`terminal.parser.registerOscHandler(8, () => true)`). `allowProposedApi` stays `false`, `windowOptions` stays at its default, and no link, clipboard or image add-on is loaded.
3. Terminal-derived text (the title, the output) is never rendered as HTML anywhere else on the page.
4. The page is served only from the loopback address. The server checks `Host` and `Origin` on every request and a token made at each start, and never puts the token in a URL or a log.
5. A major version bump needs a new review.

## node-pty: what it would take, and the alternative

To use node-pty under the review all of these would be needed: the build tools installed and approved, an offline source build with pinned Node 24 headers, a check that Node loads the built add-ons and not the prebuilds, and a fix or wrapper for the pipe security of finding 2 (it is in the C++ source, so a local patch). That is a fork of native code to maintain.

**Recommended instead: a small ConPTY helper of one's own.** The Windows pseudo-console API (`CreatePseudoConsole`, documented with a C# sample) is reachable from C# through P/Invoke, on a .NET SDK. A helper of roughly 200 lines would:

- create the pseudo-console with **anonymous** pipes (`CreatePipe`), which no other process can open, so finding 2 does not arise;
- start the program by its absolute path, with `lpApplicationName` set, so finding 3 does not arise;
- pass an explicit environment, so finding 4 does not arise;
- talk to the Node server over its own standard input and output, with a small framed protocol for input, output and resize.

It uses only Windows itself and the .NET SDK, so it adds no third-party code. The cost is code of one's own to write and test: resize, exit and clean-up, and Unicode handling, which node-pty already solves.

## What was not checked

- That the node-pty prebuilds match their source (not reproducible without the toolchain).
- Authenticode chains, timestamps and revocation beyond the signature status returning `Valid`.
- Live named-pipe ACLs under Node 24.
- The planned server and panel code, which gets its own review when it exists.
- macOS and Linux: only the Windows ConPTY path was reviewed.
