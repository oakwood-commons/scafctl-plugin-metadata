# AGENTS.md

Agent guide for `oakwood-commons/scafctl-plugin-metadata`, a scafctl provider plugin exposing the `metadata` provider for host process and solution runtime introspection.

## Commands

Repository tasks live in root `actions.yaml`. Run them with `scafctl run action <name>`:

~~~bash
scafctl run action build         # Build dist/scafctl-plugin-metadata (CGO_ENABLED=0)
scafctl run action test          # Run unit tests with -race and -shuffle=on
scafctl run action test-cover    # Run tests with atomic coverage into cover/cover.out
scafctl run action format-check  # Fail if any Go file needs gofmt -s
scafctl run action lint          # Run golangci-lint run ./...
scafctl run action lint-fix      # Run golangci-lint run --fix ./...
scafctl run action bench         # Run benchmarks with memory allocation stats
scafctl run action clean         # Remove dist/, cover/, coverage.out
scafctl run action ci            # Full local gate: format-check, lint, test, build
~~~

Validate solution definitions after editing `actions.yaml` or `examples/solution.yaml`:

~~~bash
scafctl validate -f actions.yaml
scafctl validate -f examples/solution.yaml
~~~

To test `examples/solution.yaml` against a locally built binary before publishing:

~~~bash
scafctl run action build
scafctl build plugin --force --name metadata --kind provider --version 99.0.0 --platform "$(go env GOOS)/$(go env GOARCH)=dist/scafctl-plugin-metadata$(go env GOEXE)"
scafctl validate -f examples/solution.yaml
scafctl run solution -f examples/solution.yaml
~~~

## Package Layout

- `cmd/scafctl-plugin-metadata/main.go`: Plugin entrypoint calling `sdkplugin.Serve(metadata.NewPlugin())`.
- `internal/metadata/provider.go`: `metadata.Plugin` implementation of `ProviderPlugin`, descriptor schema/output schema, pool-mode context precedence, and shell detection.
- `internal/metadata/shell_other.go`: Non-Windows parent process lookup stub.
- `internal/metadata/shell_windows.go`: Windows parent process name lookup via Toolhelp32 snapshot API.
- `internal/metadata/provider_test.go`: Unit tests for descriptor, configuration, per-execution context precedence, and shell detection.
- `internal/metadata/provider_benchmark_test.go`: Benchmarks for `ExecuteProvider` and `DescribeWhatIf`.
- `actions.yaml`: Root scafctl Solution defining local and CI tasks.
- `examples/solution.yaml`: Minimal runnable example solution exercising the `metadata` provider.
- `.github/workflows/ci.yaml`: Calls `oakwood-commons/.github/.github/workflows/go-ci.yml@v1` (`CI / DCO`, `CI / Lint`, `CI / Test`, `CI / Validate`).
- `.github/workflows/release.yaml`: Calls `oakwood-commons/.github/.github/workflows/plugin-release.yml@v1` using built-in `GITHUB_TOKEN`.

## Key Invariants

- **Provider contract coherence**: `GetProviders`, `GetProviderDescriptor`, `ExecuteProvider`, `DescribeWhatIf`, `ConfigureProvider`, `ExecuteProviderStream`, `ExtractDependencies`, and `StopProvider` must agree on `ProviderName` (`"metadata"`), zero-input schema, and `CapabilityFrom` `OutputSchemas`. Every declared capability in `Descriptor.Capabilities` MUST have a matching entry in `Descriptor.OutputSchemas`.
- **Pool-mode and per-call parity**: `ExecuteProvider` must prefer per-execution settings (`sdkprovider.SettingsFromContext`) and solution metadata (`sdkprovider.SolutionMetadataFromContext`) over the stored `ConfigureProvider` copy, falling back cleanly when context values are absent or empty.
- **Side-effect-free WhatIf**: `DescribeWhatIf` must perform no network, filesystem, or process mutations and must never expose secrets or tokens.
- **Formatting, lint, and vulnerability hygiene**: Keep all Go code `gofmt -s` clean, pass `golangci-lint` (`.golangci.yml`), `go mod tidy` with zero diff, and `govulncheck ./...` with zero reachable vulnerabilities.
- **Testing**: Write table-driven tests using `testify`, keep tests `-race`-clean, and maintain 70%+ coverage on new or changed code.

## Commits and PRs

- Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).
- Every commit must include both DCO sign-off (`-s`) and a cryptographic signature (`-S`): `git commit -s -S`.
- Keep all code, comments, docs, and examples strictly public open-source content.
- Required pull request checks are `CI / DCO`, `CI / Lint`, `CI / Test`, and `CI / Validate`.
- Follow `REVIEW.md` for code review criteria.
