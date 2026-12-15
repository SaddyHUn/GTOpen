# AGENTS.md — GTO Poker Solver Rules & Workflow

Read this file and `STATUS.md` before proposing changes, writing code, or opening PRs.

## 1. Commands
Run from repository root:
- **Fast check:** `cargo check --workspace`
- **Tests:** `cargo test --workspace`
- **Targeted test:** `cargo test -p <crate> <test_name>`
- **Lint (must pass clean):** `cargo clippy --workspace --all-targets -- -D warnings`
- **Free GPU VRAM (before Phase 2 GPU tests):** `ollama stop <model>` (or eject in LM Studio) and verify empty with `ollama ps`

## 2. Project & Hardware Constraints
- **Game Scope:** Heads-Up Postflop Hold'em (exact river, turn, flop) in Phase 1; extensible to node locking, ICM, and multiway later.
- **Language:** Stable Rust (`cargo` workspace). Isolate any `unsafe` (SIMD/FFI) behind safe wrappers with unit tests.
- **Clean-Room Policy:** Reference repos (`postflop-solver`, `GTOpen`, `DCFR-SOLVER`, etc.) are for architectural study only. Never copy-paste code verbatim, especially from GPL/AGPL repos.
- **Phase 1 (Current):** CPU + SIMD (AVX2) with deterministic multithreading.
- **Phase 2 (Planned GPU):** AMD RX 7800 XT (RDNA 3, `gfx1101`, **16 GB VRAM**) via `CubeCL` (HIP/Vulkan), `wgpu`, or native ROCm/HIP.
  - **HARD RULE:** Do NOT introduce NVIDIA/CUDA-only dependencies or assumptions.
- **Memory Layout:** Flat arena indexing and Structure-of-Arrays (SoA) buffers—no pointer-chasing trees (`Box`/`Rc`/`Arc` per node) so Phase 2 GPU offloading and `i16`/`f16` quantization stay viable without a rewrite.

## 3. Correctness & Verification Invariants
- **Exploitability Gate:** No CFR optimization, isomorphism change, or parallelization refactor is complete until exact best-response exploitability (Nash distance, % of pot) matches the reference baseline.
- **Toy-Game First:** Verify new CFR variants (CFR+, DCFR, PCFR+) on Kuhn and Leduc poker before touching Hold'em postflop trees.
- **No Test-Weakening:** Never loosen exploitability tolerances, delete assertions, or bypass checks just to make `cargo test` pass.

## 4. Multi-Agent Workflow & Escalation Rules
- **Local AI (Home 7800 XT — Ollama / LM Studio):**
  - **Owns:** `cargo check` / `clippy` / borrow-checker loops, missing imports, boilerplate unit tests (hand eval, card encoding, parsing), and summarizing long panic/backtrace logs.
  - **3-Strike Escalation Rule:** Attempt at most **3 fix-and-retest loops** on a failing test or compile error. If it still fails—or if the failure involves CFR convergence, Nash distance, suit isomorphism, or concurrency—**STOP immediately**. Output a 10-line summary of the failing test, root cause, and attempted fixes for escalation to **Gemini 4 Carbon (Medium/High)**.
- **Phase 2 VRAM Handoff (16 GB Budget):**
  - Never run local LLM inference and GPU solver kernels/benchmarks simultaneously on the 7800 XT.
  - Before executing any GPU test or `rocprof` benchmark, unload the local model with `ollama stop <model>` (or eject in LM Studio) so the solver gets the full 16 GB VRAM.
- **School (ChatGPT / Codex Cloud):** Math audits, trait/struct design, `SPEC.md` updates, unit test drafting, and small targeted PRs. Do not assume local GPU access or large flop benchmarks.
- **Home Desktop (Antigravity — Neon / Carbon):** Architecture changes, multi-file core engine work, convergence debugging, large postflop benchmarks, and GPU kernel development.
- **Handoff Rule:** At the end of every session, update `STATUS.md` (under 25 lines) with what passed, current exploitability/benchmark metrics, and the exact next task.
