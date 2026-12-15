# STATUS.md — Live Project State

- **Last Updated:** 2026-12-15 | **Where:** School - ChatGPT / Codex Cloud
- **Current Phase:** Phase 0 — Reference Digestion & Unified Spec
- **Active Branch:** `main`

## Working & Verified
- [x] `AGENTS.md` workflow rules updated and committed
- [ ] Reference solver specs extracted (`GTOpen`, `postflop-solver`, `DCFR-SOLVER`, `ucsandman/postflop`)
- [ ] Unified `SPEC.md` synthesized (Carbon Medium)
- [ ] Cargo workspace + Kuhn poker CFR baseline (Nash distance: `TBD`)

## Latest Benchmarks / Metrics
- **Kuhn Exploitability (10k iters):** `N/A`
- **River Spot Exploitability:** `N/A`
- **Peak RAM / VRAM:** `N/A`

## Current Blockers / Open Questions
- None yet.

## Next Queue
- **School (Zero-Compute):** Run extraction prompt on packed solver `.md` files; audit DCFR discounting parameters.
- **Home (Desktop / 7800 XT):** Clone reference repos, pack with `repomix`, and scaffold Rust workspace.
