# Go Repository Setup

Use these Go defaults with `bootstrap-repo` when setting up `DEVELOPMENT.md`,
CI, and coverage checks for a Go repository.

## Local Development

List the Go commands in `DEVELOPMENT.md` that let contributors reproduce each
local and CI check. Include only commands that work in the current commit:

- Run from source (for CLIs): `go run . --version`
- Build a binary (for CLIs): `go build -o mytool .`
- Lint: `golangci-lint run`
- Check module files: `go mod tidy -diff`
- Test with the race detector: `go test -race ./...`
- Check cross-package coverage total: run the coverage command below with
  `"${TMPDIR:-/tmp}/coverage.out"` and inspect it with `go tool cover -func`

## Continuous Integration

These CI defaults assume GitHub Actions. Adapt them to equivalent settings on
other CI platforms.

Set the `go` directive in `go.mod` to the current stable Go release unless
older toolchains must be supported. Configure `actions/setup-go` with
`go-version-file: go.mod` so CI uses the declared version.

Run jobs on the current stable Ubuntu runner image instead of copying older
release numbers. Pin every action to a full commit SHA (with a version
comment), and pin `golangci-lint` to an exact version so builds stay
reproducible.

In the lint job, run `go mod tidy -diff` to catch untidy module files. Then
run `golangci-lint`, adding `.golangci.yml` when the defaults do not fit.

## Code Coverage

In the test step, run tests with the race detector and measure coverage across
all packages. Write the profile to `$RUNNER_TEMP/coverage.out` on GitHub
Actions (or `"${TMPDIR:-/tmp}/coverage.out"` locally), never inside the
repository:

```sh
go test -race -count=1 -coverpkg=./... \
  -coverprofile="$RUNNER_TEMP/coverage.out" ./...
```

Because `go tool cover -func` always exits 0, compare the `total:` line
against the floor in CI so drops fail the build:

```sh
go tool cover -func="$RUNNER_TEMP/coverage.out" |
  awk -v min=98 '
    $1 == "total:" {
      sub("%", "", $3)
      if ($3 + 0 < min) { exit 1 }
    }'
```

Work toward a floor of at least 98%. Start lower while the repository is
small, because entry-point boilerplate carries more weight early on. Raise the
floor each time you add code.
