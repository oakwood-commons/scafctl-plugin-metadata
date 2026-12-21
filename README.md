# scafctl-plugin-metadata

Metadata provider plugin for scafctl. Returns runtime metadata about the host
process and currently-executing solution, including build version, CLI
arguments, working directory, entrypoint (`cli`/`api`), command path, solution
metadata, platform (`os`/`arch`), and detected shell.

## Installation

~~~bash
# Build from source using scafctl actions.yaml
scafctl run action build

# Or download from releases
gh release download --repo github.com/oakwood-commons/scafctl-plugin-metadata
~~~

## Usage

Declare the `metadata` plugin in `bundle.plugins` and reference the **metadata**
provider in resolvers (see [examples/solution.yaml](examples/solution.yaml) for
a complete runnable example):

~~~yaml
bundle:
  plugins:
    - name: metadata
      kind: provider
      version: ">=0.1.0"

spec:
  resolvers:
    runtime:
      resolve:
        with:
          - provider: metadata
~~~

Validate and run the bundled example solution:

~~~bash
scafctl validate -f examples/solution.yaml
scafctl run solution -f examples/solution.yaml
~~~

## Development

Tasks are defined in [actions.yaml](actions.yaml) and executed with `scafctl`:

~~~bash
# Run tests
scafctl run action test

# Run tests with coverage
scafctl run action test-cover

# Check formatting (gofmt -s)
scafctl run action format-check

# Run linter
scafctl run action lint

# Build plugin binary
scafctl run action build

# Full local CI pipeline
scafctl run action ci
~~~

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

Apache-2.0 -- see [LICENSE](LICENSE) for details.
