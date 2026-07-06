# morph

Form alignment + landmark matching. Two crates:

- **`morph-core`** (Rust, crates.io) — geometry primitives (bezier, contour, resample, procrustes), signature scoring, and a two-tier alignment pipeline that solves the correspondence step as a bipartite-assignment COP on the native [`csp-solver`](https://crates.io/crates/csp-solver) engine.
- **`morph-wasm`** → **`@mkbabb/morph`** (npm) — the wasm-bindgen wire layer over `morph-core`'s `alignForms` pipeline. The Cargo package is named `morph`; wasm-pack emits `@mkbabb/morph` from that name.

## Relation to `csp-solver`

`morph-core` depends on `csp-solver` the way any third-party crate would — via a crates.io semver range (`csp-solver = "0.2"`), no path key, no git-history coupling. This repo is **not** a fork of csp-solver; it consumes the published engine (specifically `csp_solver::assignment()` → `AssignmentBuilder` → `AssignmentSolution`, the general-purpose bipartite-assignment COP surface).

## Provenance

Imported from `CSC411_HW2_ProgrammingQuestion` (the csp-solver monorepo) at tag `pre-morph-excision` (`4568dc7e`) as a fresh cut — a single import commit, not a history filter. The pre-excision commit-by-commit history lives in that repo:

```
git log pre-morph-excision -- csp-solver/morph-core csp-solver/wasm-morph
```

`morph-core 0.1.0` / `@mkbabb/morph 0.1.1` shipped from there; everything from `0.2.0` onward ships from here.

## Layout

```
morph-core/     pure-Rust alignment engine (crates.io)
morph-wasm/     wasm-bindgen bindings (npm @mkbabb/morph)
```

## Build

```bash
cargo build --workspace          # native
cargo test  --workspace          # 31 morph-core tests
make -C morph-wasm wasm          # wasm-pack build --target web --release → morph-wasm/pkg
wasm-pack test --node morph-wasm # the wasm-bindgen boundary tests
```

`morph-core` and `morph-wasm` version in lockstep — but independently of `csp-solver`, which is an ordinary pinned dependency.

## License

MIT © 2026 Mike Babb
