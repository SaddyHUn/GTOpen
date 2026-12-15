# AGENTS.md — GTO Poker Solver Rules & Architecture Constraints

Read this file and `STATUS.md` before proposing changes, writing code, or opening PRs.

## 1. Project Target
- **Game Scope:** Heads-Up Postflop Hold'em (exact river, turn, flop) in Phase 1; extensible to node locking, ICM, and multiway later.
- **Language:** Stable Rust (`cargo` workspace). Minimize `unsafe`—isolate any `unsafe` (SIMD/FFI) behind safe wrappers with unit tests.
- **Clean-Room Policy:** Reference repos (`postflop-solver`, `GTOpen`, `DCFR-SOLVER`, etc.) are for studying architectural patterns only. Do not copy-paste code verbatim, especially from copyleft (GPL/AGPL) repos.

## 2. Hardware & Backend Constraints
- **Phase 1 (Current):** CPU + SIMD (AVX2) with deterministic multithreading.
- **Phase 2 (Planned GPU):** AMD RX 7800 XT (RDNA 3, `gfx1101`, **16 GB VRAM**).
  - Target GPU stacks: `CubeCL` (HIP/Vulkan), `wgpu`, or native ROCm/HIP.
  - **HARD RULE:** Do NOT introduce NVIDIA/CUDA-only dependencies or assumptions.
- **Memory Layout:** Use flat arena indexing and Structure-of-Arrays (SoA) buffers—avoid pointer-chasing trees (`Box`/`Rc`/`Arc` per node) so Phase 2 GPU offloading and `i16`/`f16` quantization stay viable without a rewrite.

## 3. Correctness & Verification Invariants
- **Exploitability Gate:** No CFR optimization, isomorphism change, or parallelization refactor is complete until exact best-response exploitability (Nash distance, % of pot) matches the reference baseline.
- **Toy-Game First:** Verify new CFR variants (CFR+, DCFR, PCFR+) on Kuhn and Leduc poker before touching Hold'em postflop trees.
- **Zero-Warning Policy:** Code must pass `cargo test` and `cargo clippy -- -D warnings`.

## 4. Environment & Workflow Split
- **School (ChatGPT / Codex Cloud):** Math audits, trait/struct design, `SPEC.md` updates, unit tests, and small targeted PRs. Do not assume access to local GPU hardware or large flop benchmarks.
- **Home Desktop (Antigravity / Local 7800 XT):** Full builds, large postflop tree benchmarks, profiling, and ROCm/GPU kernel testing.
- **Handoff Rule:** At the end of every work session, update `STATUS.md` (keep it under 25 lines) with what passed, current exploitability/benchmark numbers, and the exact next task.
