# Testing

```sh
go test ./...
golangci-lint run --path-mode=abs
```

Run the tests without `-race` locally: no package here, nor any module it imports, starts a goroutine, so the race detector has nothing to find, and it multiplies the CPU time of the large Stripe fixtures by about 12 and their memory by 3. A change that adds concurrency needs a test that exercises it and a local `go test -race ./...`.

The [CI workflow](../../.github/workflows/ci.yml) runs lint and race-enabled tests with `-count=1 -timeout 10m`. Full tests exercise the large Stripe fixture and the WebAssembly parity test. Without Node, parity skips; `-short` also skips the WebAssembly build and large fixtures. Report these skips accurately.

For intentional fixture updates, use the existing test flags and review their resulting diffs:

```sh
go test ./apispec -run Canonical -update
go test ./apispec -run Edit -update
```

Canonical byte changes require the layout-version/new-goldens procedure in [API spec invariants](../technical/apispec.md). Review edit `changes.diff` to prove untouched source stayed unchanged. Consumer-facing bridge/rule changes also need the API and frontend/CLI regressions using the matching kit version.

Documentation-only changes need local-link, command-provenance and `git diff --check` validation. The repository has no Markdown linter configured.
