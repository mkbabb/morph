.PHONY: wasm clean

# Build the cdylib via wasm-pack into pkg/. The --target web flag emits an ES
# module loadable from a browser via dynamic import() and via a default async
# init() — this is the exact shape @mkbabb/morph consumers import
# (`import init, { alignForms } from "@mkbabb/morph/morph.js"`), so it MUST stay
# --target web (a bundler-target rebuild would emit a different JS surface and
# break those consumers). --scope mkbabb binds the @mkbabb npm scope so the
# emitted pkg/package.json name is `@mkbabb/morph`, not bare `morph`.
# pkg/ is gitignored, so the build output is never tracked; wasm-pack's
# auto-generated pkg/.gitignore is left in place.
wasm:
	wasm-pack build --target web --release --scope mkbabb --out-dir pkg

clean:
	rm -rf pkg target
