---
name: go-cli
description: Use when building, structuring, or reviewing a Go CLI
  (command-line tool). Guides entry points, Cobra commands, command tests,
  package layout, and embedded versions.
---

# Go CLI

Keep Go CLIs thin, explicit, and testable by separating command wiring from
domain logic and avoiding global state.

## Entry Point

Keep root `main.go` minimal so it only calls `os.Exit(cmd.Execute())`.

```go
package main

import (
	"os"

	"example.com/mytool/cmd"
)

func main() {
	os.Exit(cmd.Execute())
}
```

In `cmd/root.go`, handle signals in `Execute()` with `signal.NotifyContext`
and `ExecuteContext`, print errors to `os.Stderr`, and return an exit code.
Never call `os.Exit` inside commands, because it skips deferred cleanup and
breaks tests.

```go
// Execute runs the root command and returns the process exit code.
func Execute() int {
	ctx, stop := signal.NotifyContext(
		context.Background(), os.Interrupt, syscall.SIGTERM,
	)
	defer stop()

	if err := NewCommand().ExecuteContext(ctx); err != nil {
		_, _ = fmt.Fprintln(os.Stderr, "mytool:", err)
		return 1
	}
	return 0
}
```

## Commands

Use standalone `github.com/spf13/cobra` without `viper`. Build a fresh command
tree in `NewCommand()` with local flag structs instead of package globals so
tests stay isolated.

### Root Command

Expose `--version` on the root command via `Version` and `SetVersionTemplate`
instead of adding a `version` subcommand. Set `SilenceUsage` and
`SilenceErrors` to `true` so `Execute()` prints errors once without usage
text. If a skeleton root has no subcommands yet, pair `Args: cobra.NoArgs`
with a `RunE` returning `cmd.Help()` so stray arguments fail.

```go
// NewCommand constructs the root CLI command tree.
func NewCommand() *cobra.Command {
	root := &cobra.Command{
		Use:           "mytool",
		Short:         "Validate and apply repository configuration",
		Version:       version.Version,
		SilenceUsage:  true,
		SilenceErrors: true,
	}
	root.SetVersionTemplate("mytool {{.Version}}\n")
	root.AddCommand(newLintCommand())
	return root
}
```

### Subcommands

Put each subcommand in `cmd/<cmd>.go` with `cmd/<cmd>_test.go`. In
`new<Cmd>Command()`, bind flags to a local `<cmd>Options` struct and delegate
`RunE` to `run<Cmd>(cmd, opts)`. Set `Args: cobra.NoArgs` on subcommands that
take no positional arguments, because Cobra otherwise ignores extra arguments.

Write output through `cmd.OutOrStdout()` and `cmd.ErrOrStderr()`. Pass
`cmd.Context()` to operations that accept a context, such as network or
subprocess calls, so cancellation propagates. Prefer explicit flags with
working-directory defaults (such as `--config` defaulting to
`.github/config.yaml`), expecting end users to run from the repository root or
pass the flag. Do not add git-remote or parent-directory auto-detection until
a concrete requirement calls for it.

```go
type lintOptions struct {
	configPath string
}

func newLintCommand() *cobra.Command {
	var opts lintOptions
	c := &cobra.Command{
		Use:   "lint",
		Short: "Validate .github/config.yaml",
		Args:  cobra.NoArgs,
		RunE: func(cmd *cobra.Command, _ []string) error {
			return runLint(cmd, opts)
		},
	}
	c.Flags().StringVar(
		&opts.configPath,
		"config",
		".github/config.yaml",
		"Path to config file",
	)
	return c
}

func runLint(cmd *cobra.Command, opts lintOptions) error {
	if _, err := config.Load(opts.configPath); err != nil {
		return err
	}
	_, err := fmt.Fprintf(
		cmd.OutOrStdout(), "OK: %q is valid.\n", opts.configPath,
	)
	return err
}
```

### Testing Commands

Test commands by running a fresh command tree against in-memory buffers with
`SetOut`, `SetErr`, and `SetArgs` so tests do not touch process globals.
Always pass a non-nil slice to `SetArgs` (even `[]string{}` for zero-argument
runs), or Cobra reads `os.Args`:

```go
var stdout, stderr bytes.Buffer
c := NewCommand()
c.SetOut(&stdout)
c.SetErr(&stderr)
c.SetArgs([]string{"lint", "--config", path})

if err := c.Execute(); err != nil {
	t.Fatalf("unexpected error: %v", err)
}
if stderr.Len() != 0 {
	t.Fatalf("unexpected stderr: %q", stderr.String())
}
if !strings.Contains(stdout.String(), "is valid") {
	t.Fatalf("stdout = %q, want valid message", stdout.String())
}
```

## Package Layout

Keep `cmd/` limited to CLI wiring, flags, exit codes, and output formatting.
Put domain logic in focused `internal/` packages following `design-abstraction`
so each package hides substantial work behind a small contract.

```text
.
├── main.go               Entry point delegating to cmd.Execute()
├── cmd/                  CLI commands, flags, I/O wiring, and exit codes
└── internal/
    ├── config/           Config loading and validation
    ├── github/           External API client and domain operations
    └── version/          Application version embedded from version.txt
```

## Embedded Version

Store the version in `internal/version/version.txt`, because `//go:embed`
cannot read files outside the package directory, and trim whitespace:

```go
package version

import (
	_ "embed"
	"strings"
)

//go:embed version.txt
var versionText string

// Version is the application version embedded at build time.
var Version = strings.TrimSpace(versionText)
```

Skip `-ldflags` injection and `runtime/debug.ReadBuildInfo` until release
automation needs them. A plain text file lets release tooling bump the version
without parsing Go, and works under `go run`, `go build`, and `go test`.
