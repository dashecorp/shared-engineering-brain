# Bundle: tools, ecosystem pypi

Whole records of type tool in id order, 3 records from tool/pypi/espeakng-loader/0.2.4 to tool/pypi/phonemizer-fork/3.3.1. Each record follows a heading that names its id, as its file reads in this release; a relative link in a record is relative to that file.

## tool/pypi/espeakng-loader/0.2.4

---
id: tool/pypi/espeakng-loader/0.2.4
type: tool
title: "espeakng-loader 0.2.4 (espeak-ng for Python, macOS arm64)"
summary: "espeakng-loader 0.2.4 ships the espeak-ng 1.52.0 library and data for Python; reviewed as a dependency of kokoro-onnx, macOS arm64 wheel only."
aliases: ["espeakng-loader", "espeakng loader 0.2.4", "libespeak-ng 1.52.0"]
status: current
observed_on: 2026-12-16
sources:
  - id: source/public-review-kokoro-onnx-0-4-7
    retrieved: 2026-12-16T00:12:04Z
    snapshot_sha256: "c6cf009ecbee803c955f63e6d9ce39c4ff393c7db3c51af280ae1a4c58746147"
    path: "../../../../sources/public-review-kokoro-onnx-0-4-7.md"
    read_on: 2026-12-16
links: [tool/pypi/kokoro-onnx/0.4.7, tool/pypi/phonemizer-fork/3.3.1]
unknowns: []
schema: 1
ecosystem: pypi
name: "espeakng-loader"
version: "0.2.4"
integrity: sha256:d27cdca31112226e7299d8562e889d3e38a1e48055c9ee381b45d669072ee59f
audited: 2026-11-16
audit:
  install_scripts: 0
  capabilities: [native-code]
  source: files.pythonhosted.org
  source_read: false
reviewed: 2026-11-16
reviewer: review-agent
verdict: pass-with-conditions
evidence: "The weakest trust signal of the set (10 stars, 3 forks), so its native library was checked directly: libespeak-ng.1.52.0.dylib links only the system C and C++ libraries, none of its 111 undefined symbols is a socket, DNS, exec, fork, popen, posix_spawn or dlopen function, and it is ad-hoc signed. A pattern scan of its Python found no network or process use. All 371 installed files matched their RECORD hashes."
notes: "The integrity is the SHA-256 of the macosx_11_0_arm64 wheel on PyPI, read on 2026-12-15; the RECORD hashes of the reviewed installation equal those inside that wheel. The five other platform wheels were not reviewed."
risks: []
conditions:
  - "Used only as a dependency of kokoro-onnx 0.4.7, in its reviewed code path: Python in isolated mode, in a sandbox that denies network access."
  - "The macOS arm64 wheel with the integrity above only; another platform wheel or version needs a delta review."
  - "Licence: MIT for the package; the espeak-ng library and data it ships are GPL-3.0, which governs redistributing them, not the generated audio."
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
| Pin | SHA-256 of the macOS arm64 wheel |
| Native code | libespeak-ng 1.52.0 |

## tool/pypi/kokoro-onnx/0.4.7

---
id: tool/pypi/kokoro-onnx/0.4.7
type: tool
title: "kokoro-onnx 0.4.7 (offline text to speech)"
summary: "kokoro-onnx 0.4.7, a Python wrapper that runs the Kokoro v1.0 voice model with onnxruntime; no network path in its code; reviewed for offline synthesis."
aliases: ["kokoro-onnx", "kokoro onnx 0.4.7", "kokoro tts"]
status: current
observed_on: 2026-12-16
sources:
  - id: source/public-review-kokoro-onnx-0-4-7
    retrieved: 2026-12-16T00:12:04Z
    snapshot_sha256: "c6cf009ecbee803c955f63e6d9ce39c4ff393c7db3c51af280ae1a4c58746147"
    path: "../../../../sources/public-review-kokoro-onnx-0-4-7.md"
    read_on: 2026-12-16
links: [tool/pypi/espeakng-loader/0.2.4, tool/pypi/phonemizer-fork/3.3.1]
unknowns: []
schema: 1
ecosystem: pypi
name: "kokoro-onnx"
version: "0.4.7"
integrity: sha256:492599a54dcdbe62f90cf4f3d94c6c7fcd069adbbb9f6b71f79bcfb3cb66128b
audited: 2026-11-16
audit:
  install_scripts: 0
  capabilities: [native-code]
  source: files.pythonhosted.org
  source_read: true
reviewed: 2026-11-16
reviewer: review-agent
verdict: pass-with-conditions
evidence: "All five source files read: imports are the standard library, numpy, onnxruntime, phonemizer, espeakng_loader and colorlog; the voices file is loaded with allow_pickle off; the ONNX session uses the CPU provider and no custom-op library. A pattern scan found no network, process or eval use. Every installed file matched its RECORD hash. Synthesis ran in a sandbox that denies network access. Both model files matched the official release."
notes: "The integrity is the SHA-256 of the py3-none-any wheel on PyPI, read on 2026-12-15; the RECORD hashes of the reviewed installation equal those inside that wheel. The sdist was not reviewed. English voices only."
risks: []
conditions:
  - "Only the reviewed code path runs: Python in isolated mode, in a sandbox that denies network access, with a script that imports kokoro_onnx and the standard library only."
  - "Only the v1.0 model files: kokoro-v1.0.onnx (325,532,387 bytes, SHA-256 7d5df8ecf7d4b1878015a32686053fd0eebe2bc377234608764cc0ef3636a6c5) and voices-v1.0.bin (28,214,398 bytes, SHA-256 bca610b8308e8d99f32e6fe4197e7ec01679264efed0cac9140fe9c29f1fbf7d), checked again after any download."
  - "Only with espeakng-loader 0.2.4, phonemizer-fork 3.3.1, onnxruntime 1.26.0, numpy 2.4.6 and the colorlog version of the review. An upgrade of any of them needs a delta review."
  - "No other package of the same environment is imported in the same process; the review covers none of them."
  - "Licences: the model is Apache-2.0 and kokoro-onnx MIT; phonemizer-fork and espeak-ng are GPL-3.0, which governs redistributing their code, not the generated audio."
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
| Pin | SHA-256 of the py3-none-any wheel |
| Install scripts | none (a wheel) |
| Network | none in the code path |

## tool/pypi/phonemizer-fork/3.3.1

---
id: tool/pypi/phonemizer-fork/3.3.1
type: tool
title: "phonemizer-fork 3.3.1 (text to phonemes)"
summary: "phonemizer-fork 3.3.1, a fork of phonemizer that turns text into phonemes through espeak-ng; reviewed as a dependency of kokoro-onnx."
aliases: ["phonemizer-fork", "phonemizer fork 3.3.1", "phonemizer"]
status: current
observed_on: 2026-12-16
sources:
  - id: source/public-review-kokoro-onnx-0-4-7
    retrieved: 2026-12-16T00:12:04Z
    snapshot_sha256: "c6cf009ecbee803c955f63e6d9ce39c4ff393c7db3c51af280ae1a4c58746147"
    path: "../../../../sources/public-review-kokoro-onnx-0-4-7.md"
    read_on: 2026-12-16
links: [tool/pypi/kokoro-onnx/0.4.7, tool/pypi/espeakng-loader/0.2.4]
unknowns: []
schema: 1
ecosystem: pypi
name: "phonemizer-fork"
version: "3.3.1"
integrity: sha256:452e4b3f4fe4724a4c46c55eb6926c2b0a7abefd72a893549de139f80874162c
audited: 2026-11-16
audit:
  install_scripts: 0
  capabilities: [native-code, process-spawn]
  source: files.pythonhosted.org
  source_read: false
reviewed: 2026-11-16
reviewer: review-agent
verdict: pass-with-conditions
evidence: "A pattern scan for socket, urllib, http, requests, urlopen, subprocess, os.system, os.popen, eval, exec and pickle found one hit, subprocess in the Festival backend. The espeak backend, which kokoro-onnx uses, calls espeak-ng through ctypes. Its metadata names the upstream phonemizer authors. All 36 installed files matched their RECORD hashes."
notes: "The integrity is the SHA-256 of the py3-none-any wheel on PyPI, read on 2026-12-15; the RECORD hashes of the reviewed installation equal those inside that wheel. The sdist was not reviewed, and the Festival backend was not installed."
risks: []
conditions:
  - "Used only as a dependency of kokoro-onnx 0.4.7, through the espeak backend, in its reviewed code path: Python in isolated mode, in a sandbox that denies network access."
  - "The Festival backend, which starts a process, is not used."
  - "Licence: GPL-3.0, which governs redistributing its code, not the generated audio. A version change needs a delta review."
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
| Pin | SHA-256 of the py3-none-any wheel |
| Backend in use | espeak, through ctypes |
