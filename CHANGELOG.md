# Changelog — morph

Repo-level notes for the two artifacts this workspace ships:

- **`morph-core`** — the Rust alignment engine (crates.io). Per-crate detail in
  [`morph-core/CHANGELOG.md`](morph-core/CHANGELOG.md).
- **`@mkbabb/morph`** (Cargo crate `morph`, dir `morph-wasm/`) — the wasm-bindgen
  bindings (npm). Per-crate detail in [`morph-wasm/CHANGELOG.md`](morph-wasm/CHANGELOG.md).

The two version in lockstep with each other, and independently of `csp-solver`
(an ordinary crates.io dependency pinned by a semver range).

## 0.2.0 — 2026-07-06 — excision from csc411

The repo's first release. `morph-core` and `morph-wasm` were cut from the
`csp-solver` monorepo (`CSC411_HW2_ProgrammingQuestion`) at tag
`pre-morph-excision` (`4568dc7e`) as a **fresh cut** — a single import commit,
not a history filter (9 clean commits, ~3,100 lines; the pre-excision history
stays reachable in that repo via `git log pre-morph-excision -- csp-solver/morph-core`).

- **`morph-core@0.2.0`** (crates.io) — csp-solver dependency is now registry-only
  (`csp-solver = "0.2"`, the `path` key dropped). Carries the `align.rs`
  decomposition (`align/{mod,tier1,tier2,pairwise}.rs`), lazy Tier-2 cost matrix,
  centroid memoization, and the scratch arena landed in csc411 ahead of the move.
  The consumed engine surface (`csp_solver::assignment()` + `AssignmentBuilder` +
  `AssignmentSolution.assign`) is unchanged across the csp-solver 0.1→0.2 bump.
- **`@mkbabb/morph@0.2.0`** (npm) — the `pointPairs` wire-through (additive,
  backward compatible) + the first `#[wasm_bindgen_test]`s + the repo move. The
  wire format is unchanged for callers that omit `pointPairs`.

Both artifacts previously shipped from the monorepo: `morph-core@0.1.0` and
`@mkbabb/morph@0.1.1` (2026-05-28). Those entries live in the per-crate
changelogs as historical record.
