# Independent Project Intake and Initial Audit

**Project:** Kimi K3 in C  
**Repository:** https://github.com/dbjr-537/Ai-kimi-k3-in-c  
**Upstream:** https://github.com/FareedKhan-dev/kimi-k3-in-c  
**Audit branch:** `audit/initial-review-2026-12-08`  
**Review date:** 2026-12-08  
**Status:** Intake and preliminary static review; implementation approval NOT granted

## 1. Provenance and preservation

- The destination repository already existed before this review.
- GitHub identifies it as a fork of `FareedKhan-dev/kimi-k3-in-c`.
- The destination's parent is the upstream repository above.
- Both repositories currently report the same main-branch HEAD: `b26ee8231bfa4390545ef2aec3576fd834b92ba7`.
- Recent commit SHAs and messages inspected in both repositories match, preserving upstream history and attribution.
- The upstream repository was read-only during this review. No upstream files, branches, settings, or issues were changed.
- The destination `main` branch was not changed. This review is isolated on `audit/initial-review-2026-12-08`.

## 2. Scope inspected

Read-only inspection covered repository metadata, README, LICENSE, NOTICE, SECURITY.md, pyproject.toml, Makefile, CMakeLists.txt, CI workflow, downloader and setup scripts, and directory inventories for source, scripts, tests, docs, and CI.

The repository is a C99 inference engine with Python support tooling. The source tree is separated into cache, chat, CLI, core, I/O, model binding, and tokenizer areas. It also contains build/test fixtures, scripts, documentation, and a vendored third-party directory.

This is not yet a complete line-by-line source audit. No build or test was executed in a controlled environment as part of this initial review.

## 3. Licensing and attribution

- The engine repository declares Apache License 2.0 and includes a LICENSE file.
- NOTICE identifies vendored files under `third_party/`, describes declared modifications, and retains their original-license/copyright status.
- CONTRIBUTORS.md is present and should be retained.
- The repository states that model weights are not included and are separately distributed by Moonshot AI under a separate license.
- Before any deployment or redistribution, independently verify the exact license and terms for the specific Kimi K3 weight revision and any tokenizer/model artifacts obtained with it. The engine's Apache license does not grant rights to model weights.
- Keep upstream copyright, license, NOTICE, contributor attribution, and modified-file notices intact. Do not replace upstream ownership notices with project branding.

## 4. Preliminary technical findings

### 4.1 Resource feasibility — blocking for full-model deployment

The upstream documentation states:
- Model checkpoint: approximately 1.56 TB across 96 Safetensors shards.
- Packed trunk: approximately 109 GB additional storage.
- Minimum reported peak resident memory: approximately 8.24 GB.
- At low-memory presets, model data is repeatedly streamed from storage; throughput is therefore dominated by storage bandwidth, I/O pattern, CPU kernels, and cache behavior.

The 8.24 GB figure is a reported measurement, not a guarantee that any 8 GB machine can run reliably. OS overhead, available memory, concurrent services, swap, filesystem space, and storage performance must be measured. A full checkpoint plus packed trunk requires substantially more than 1.6 TB of usable storage, plus working headroom.

**Gate:** Do not download the full checkpoint or pack the trunk until a target host passes a measured free-space, memory, CPU-feature, and sustained-I/O preflight.

### 4.2 Download and checkpoint integrity

Positive controls observed:
- The downloader resolves the Hugging Face model revision to a commit and uses that revision for download and verification.
- It checks free space before a full download.
- Full-download mode checks shard count, total bytes, and per-shard sizes.
- Full-download mode then invokes Hugging Face cache verification against the pinned revision, unless explicitly bypassed with `K3_SKIP_CHECKSUM=1`.
- The script does not print the Hugging Face token and documents credential handling.

Limitations and follow-up:
- Size checks alone do not prove file authenticity; same-size substitution is possible.
- The explicit checksum-skip environment variable weakens the final integrity gate and must not be enabled in any release or production workflow.
- Partial-layer mode checks per-shard sizes but does not run the full checkpoint checksum verification. Treat partial checkpoints as test-only artifacts and record that integrity limitation.
- Verify the behavior of the exact installed Hugging Face CLI version and cache verification semantics in an isolated test before allowing a large download.

### 4.3 Untrusted input and parser security

SECURITY.md correctly identifies Safetensors headers, packed trunk files, JSON configuration, and tokenizer files as untrusted input. It describes bounds on parser reads, nesting, element counts, header lengths, and index sizes.

These are security design claims, not independently verified findings. The next review must inspect the C parser and I/O paths for integer overflow, allocation-size overflow, bounds enforcement, truncation handling, malformed offsets, path handling, alignment assumptions, race conditions, and undefined behavior. Run sanitizers and malformed-input tests before considering the engine safe to deploy.

### 4.4 Build and CI

- Makefile is documented as the reference build; CMake is an alternative.
- CI workflow defines Linux GCC/Clang and macOS build/test jobs.
- The repository currently has only a Dependabot dependency-graph run visible in the recent Actions run list; that is not evidence that the project's CI test matrix has passed.
- The `main` branch is currently reported as unprotected.
- Build/test reproducibility, compiler versions, CI workflow action pinning, and branch protections remain to be checked.

### 4.5 Python tooling and dependency risk

The pyproject declares exact versions for NumPy, PyTorch, Ruff, and tiktoken. Exact pins improve repeatability but do not by themselves establish supply-chain safety or platform compatibility. Confirm Python-version support, wheel availability, transitive dependency resolution, hashes/lockfile strategy, and whether PyTorch is required for runtime or only reference/test tooling.

## 5. Preliminary risk register

| Area | Initial status | Required next action |
|---|---|---|
| Upstream preservation | Pass | Continue using isolated branches; never push to upstream |
| Fork provenance/history | Pass at inspected HEAD | Preserve parent relationship and full history |
| Engine license | Declared Apache-2.0 | Retain LICENSE/NOTICE and review third-party notices |
| Model-weight rights | Unverified | Verify official model license and use restrictions |
| Hardware/storage feasibility | High / blocking | Measure target host before downloading weights |
| Checkpoint integrity | Partial controls present | Test pinned-revision verification; prohibit checksum bypass |
| C parser memory safety | Not yet audited | Source review, sanitizers, fuzz/malformed fixtures |
| Build/test status | Not yet independently verified | Run weightless suite in isolated environment |
| CI/branch protection | CI workflow exists; no recent matrix evidence | Trigger/inspect CI and configure protection after review |
| Runtime/API integration | Not assessed | Keep standalone until interface and threat model are reviewed |

## 6. Required next work packages

1. **Complete source inventory:** enumerate every tracked file, classify original/vendored/generated/test/model documentation, and record upstream path, commit, license, and local modifications.
2. **Dependency and supply-chain audit:** inspect vendored headers, Python dependencies, GitHub Actions, shell utilities, download endpoints, and external model artifacts.
3. **C security review:** prioritize Safetensors parsing, JSON/config parsing, tokenizer loading, packed-trunk reads, allocation arithmetic, memory mapping/direct I/O, and state/cache handling.
4. **Build and test:** run the documented weightless build/test suite in an isolated Linux environment; add ASan/UBSan and static-analysis runs where supported. Do not fetch the 1.56 TB model for these tests.
5. **Hardware benchmark:** measure the actual target host's CPU features, RAM headroom, SSD free space, sustained random/sequential reads, and expected token latency. Use a small, explicitly partial fixture before considering any full-model download.
6. **Integration design:** only after the above gates pass, evaluate a local CLI/service adapter, process isolation, resource limits, authentication, and whether this engine is useful as a backend for other AI projects.

## 7. Change-control rules

- Preserve upstream unchanged.
- Do not modify `main` during the audit.
- Keep audit work on named branches and use reviewable commits.
- Do not download model weights, execute untrusted artifacts, install project dependencies globally, or run privileged scripts as part of initial static review.
- Do not claim successful compilation, tests, model inference, or production readiness until the corresponding checks have actually run and their outputs are recorded.
- Any code change must include provenance, license review, tests, and a documented reason.

## 8. Current decision

**Proceed with audit only. No implementation, deployment, model-weight download, or integration is approved by this document.** The immediate priority is to verify parser safety, licensing boundaries, build reproducibility, and real hardware feasibility without altering upstream or the destination's `main` branch.
