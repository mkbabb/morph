# Changelog — morph-core

Form-alignment + landmark-matching primitives built on `csp-solver`. Versioned
in lockstep with `@mkbabb/morph` (the `morph-wasm` bindings), and **independently
of `csp-solver`** — which is an ordinary crates.io dependency pinned by a semver
range, not a version this crate tracks.

`0.1.0` shipped from the csp-solver monorepo (`CSC411_HW2_ProgrammingQuestion`);
`0.2.0` onward ships from `github.com/mkbabb/morph`. See that repo's root
`CHANGELOG.md` for the excision provenance and `csp-solver`'s own changelog for
the engine's history.

## 0.2.0 — 2026-07-06

First release from the `mkbabb/morph` repo. The `align.rs` decomposition and its
coverage were landed in csc411 ahead of the excision (grand-uplift W11) so they
traveled with the crate; the dependency-edge change is the excision itself.

### Changed

- **csp-solver dependency is now registry-only**: `csp-solver = "0.2"` (the
  `path = ".."` key is gone — this crate no longer lives inside the csp-solver
  workspace). 0.2 is the kernel wave: `Ordering::DomWdeg → Mrv` rename,
  `SolveConfig::backjumping` removal, `SolveConfig::default()` value changes. The
  consumed surface (`csp_solver::assignment()` + the `AssignmentBuilder` fluent
  methods + `AssignmentSolution.assign`) is unchanged across the bump.
- **`align.rs` (512 L) decomposed** into `align/{mod,tier1,tier2,pairwise}.rs`:
  the Tier-1 signature fast path, the Tier-2 CSP path (via the native
  `AssignmentBuilder`), and the shared per-pair geometry pipeline are now
  separate cohesive modules behind the single `align_forms` entry point.
- **Lazy Tier-2 cost matrix**: the cost matrix is scored with the O(1)
  topology+centroid metric only; the resample+rotate+Procrustes per-pair
  pipeline runs O(n) times over the solver's winning pairs instead of O(n²)
  over every cost-matrix cell.
- **Centroid memoization**: `Subpath` gains a precomputed `centroid` field
  (symmetric with `bbox`/`signed_area`), read by the cost matrix and the
  per-pair pipeline in place of re-densifying the contour on every call.
- **Scratch arena**: `PairScratch` owns the per-pair geometry buffers, reused
  across every materialized pair; the equal-anchor-count path allocates only the
  two segment vectors that escape into the returned `SubpathPair`.

### Removed

- `AlignInternalResult` and the Tier-2 residual cache: the cached
  residual/shift/Procrustes fields were write-only once scoring stopped reading
  the residual term.

## 0.1.0 — 2026-05-28

First crates.io publish, from the csp-solver monorepo (workspace release G.W5).
Ported from `bbnf-buddy/src/forms/*` and `src/geometry/*`: geometry primitives
(bezier, contour, resample, procrustes), the signature + two-tier align
orchestration built on the native `csp_solver::AssignmentBuilder`, proptest
coverage, and criterion benches. Depended on `csp-solver` via a version-pinned
dependency alongside the workspace path (`csp-solver = { version = "0.1.0",
path = ".." }`).
