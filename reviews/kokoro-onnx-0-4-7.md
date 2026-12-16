# Security review: kokoro-onnx 0.4.7 for offline text to speech

A stripped public copy of a private security review dated 2026-11-16, written by the reviewer. It keeps the findings, the pins, the hashes and the conditions, in generic words. The machine, its paths, the people and the use are left out.

**Verdict: pass with conditions.** It is local inference with no network path in the code it runs. The installed files match their package hashes, and both model files match the official release.

## Scope

The code path that importing `kokoro_onnx` loads, in a Python 3.14 virtual environment on a macOS arm64 machine, and nothing else in that environment:

| Package | Version | Publisher and licence | Role |
|---|---|---|---|
| kokoro-onnx | 0.4.7 | its author, MIT | The wrapper: tokenizer, batching, ONNX session |
| espeakng-loader | 0.2.4 | the same author, MIT | Ships `libespeak-ng.1.52.0.dylib` and `espeak-ng-data` |
| phonemizer-fork | 3.3.1 | a fork of the phonemizer project, GPL-3.0 | Text to phonemes through espeak-ng (ctypes) |
| colorlog | 6.10.1 | its author, MIT | Log colours |
| onnxruntime | 1.26.0 | its vendor, MIT | Runs the model |
| numpy | 2.4.6 | the NumPy project | Arrays; loads the voices file |

The environment held many other packages, among them torch, gradio and several hosted-voice clients. Kokoro imports none of them, and this review does not cover them.

## Trust signals

- The kokoro-onnx repository: 2,892 stars, 323 forks, 12 contributors, MIT, created 2025-01-03, last push 2026-09-01, not archived. The author's account dates from 2020-02-23, with 48 public repositories and 546 followers.
- The espeakng-loader repository is small: 10 stars, 3 forks, MIT, created 2025-01-04. It is the weakest trust signal, so its native library was checked directly (below).
- The metadata of phonemizer-fork names the upstream phonemizer authors.
- onnxruntime is its vendor's own package.
- The model is the Kokoro-82M voice model (Apache-2.0), exported to ONNX by the author of kokoro-onnx.

## Source and behaviour

- **kokoro-onnx, all five files read.**
  - It imports only the standard library, numpy, onnxruntime, phonemizer, espeakng_loader and colorlog.
  - `np.load(voices_path)` runs with the numpy 2.x default `allow_pickle=False`, so the voices file cannot carry code.
  - The ONNX session uses `CPUExecutionProvider` and registers no custom-op library.
  - URLs appear only in comments and error messages.
- **A pattern scan** of kokoro_onnx, phonemizer, espeakng_loader and colorlog for socket, urllib, http, requests, httpx, aiohttp, urlopen, subprocess, os.system, os.popen, eval, exec and pickle. The only hit is `subprocess` in the Festival backend of phonemizer. Kokoro uses the espeak backend, and Festival was not installed.
- **The native library** `libespeak-ng.1.52.0.dylib`:
  - It links only the system libraries `libSystem.B.dylib` and `libc++.1.dylib`.
  - None of its 111 undefined symbols is a socket, DNS, curl, exec, fork, popen, posix_spawn or dlopen function.
  - It is ad-hoc signed, as pip wheels are.
- **Integrity.** Every installed file of kokoro-onnx (11), espeakng-loader (371), phonemizer-fork (36) and colorlog (10) matches its `RECORD` hash. Nothing changed after installation.
- **Startup hooks.** The only `.pth` file in the environment is the standard `distutils-precedence.pth` of setuptools. Python in isolated mode (`-I`) keeps environment variables and the user site out.
- **Model files**, checked against the official release of the v1.0 model files:
  - the voices file, `voices-v1.0.bin`: 28,214,398 bytes, SHA-256 `bca610b8308e8d99f32e6fe4197e7ec01679264efed0cac9140fe9c29f1fbf7d`, equal to the digest GitHub publishes for that file;
  - the model, `kokoro-v1.0.onnx`: 325,532,387 bytes, SHA-256 `7d5df8ecf7d4b1878015a32686053fd0eebe2bc377234608764cc0ef3636a6c5`. GitHub publishes no digest for the older `model-files-v1.0` release, so the official file was hashed as it downloaded on 2026-11-16, with the same result.
- **Runtime proof.** Synthesis ran in a macOS sandbox profile that denies all network access, and produced audio. In the same sandbox an HTTPS request to github.com could not resolve the host, so the block was real.

## Alternatives

Hosted voices cost credits per character. Heavier local voice models need torch. Kokoro is the smallest offline option with British English voices, and it speaks English only.

## High-risk assessment

It asks for no admin rights, no browser access and no system settings. It reads two model files and writes only the output path given to it. Not high-risk.

## Conditions

1. **Only the reviewed code path runs**, with network access blocked: Python in isolated mode, in a sandbox that denies network access, running a script that imports `kokoro_onnx` and the standard library only.
2. **Model files:** only the two files with the SHA-256 values above. The hashes are checked again after any download.
3. **Versions:** the review covers the versions in the scope table. An upgrade of any of them needs a delta review.
4. **The rest of the environment is not covered by this review.** No other package of it is imported in the same process.
5. **Licences:** the model is Apache-2.0, and kokoro-onnx and espeakng-loader are MIT. phonemizer-fork and espeak-ng are GPL-3.0, which governs redistributing their code, not the generated audio.
