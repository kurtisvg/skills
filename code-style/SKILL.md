---
name: code-style
description: Use when editing or reviewing code, tests, or embedded scripts
  and SQL. Guides writing clear, concise, human-readable code, including line
  wrapping, control flow, file layout, naming, comments, helpers, and tests.
---

# Code Style

Write clear, concise, human-readable code. Favor straightforward code that a
person can scan and understand without guessing intent.

Apply these preferences only to the code you change. Preserve existing
behavior, and do not reformat unrelated code. When the user corrects one
line, look for the preference behind it and apply that preference across the
current change.

Language syntax and required formatters take precedence over these
preferences. In Go, run `gofmt` first, and also check what `gofmt` does not
format, such as long lines and string literals.

## Line Wrapping

Aim for lines of about 88 characters. Treat this as a target, not a hard
limit. Keep short signatures and calls on one line while they stay easy to
read.

When a line needs to wrap, prefer breaking at a higher syntactic level.
Breaking inside a nested call hides the structure of the statement.

**Before:**

```go
total := basePrice(order) + shippingCost(order.Address,
	order.Weight)
```

**After:**

```go
total := basePrice(order) +
	shippingCost(order.Address, order.Weight)
```

Place each line break where the reader can follow the expression without
backtracking:

- When breaking at an assignment, break after the assignment operator.
- Keep a function name attached to its opening parenthesis.
- Keep a comma attached to the token before it.
- Keep an arrow (`=>`) attached to its parameters in an arrow function. Break
  after the arrow only when a single expression without braces follows.

When a call, literal, or list spans multiple lines, put parallel arguments or
entries on separate lines and indent them consistently. Keep short, related
arguments on one line instead of splitting them just because there are
several.

```go
project, err := manager.Create(ctx, id, displayName)

server, err := NewServer(
	WithAddress(address),
	WithWorkspace(workspace),
	WithLogger(logger),
)
```

The first call is short, so its three arguments share one line. The second
call wraps, so each option gets its own line.

## Embedded Code

Format embedded shell scripts and SQL inside string literals as readable
blocks. Expand shell `case` branches and SQL clauses onto separate lines, and
indent the embedded code one level deeper than its enclosing statement.

**Before:**

```go
	script := `#!/bin/sh
while IFS= read -r line; do case "$line" in ping) echo ok;; *) echo bad;; esac; done
`
```

**After:**

```go
	script := `#!/bin/sh
		while IFS= read -r line; do
			case "$line" in
				ping)
					echo ok
					;;
				*)
					echo bad
					;;
			esac
		done
	`
```

Do not let added indentation change what the embedded code means. A raw
string preserves every space and tab inside it. When exact whitespace
matters, pass the literal through a helper that strips the shared
indentation.

```go
	query := dedent(`
		SELECT id, name
		FROM projects
		WHERE state = 'ready'
		ORDER BY name
	`)
```

Here `dedent` removes the leading newline and the common indentation. The
source stays readable, and the runtime string carries no extra whitespace.

## File Layout

Group related code into focused files by concern instead of piling unrelated
types and behavior into one large file. A reader looking for error types or
input parsing should find a dedicated file instead of scrolling past core
logic.

For example, a validation package often defines structured error types and
custom formatting. Put `ValidationError` and `ValidationErrors` in
`errors.go` instead of keeping them in `validate.go`. Keep the split coarse
enough that each file owns a clear responsibility. Do not create a separate
file for every small type.

## Control Flow

Keep the happy path aligned to the left. Return early on errors and edge
cases so the main path stays flat and easy to scan. Use blank lines between
logical phases, not between every statement.

**Before:**

```go
func load(path string) (*Config, error) {
	data, err := os.ReadFile(path)
	if err == nil {
		var config Config
		if err := json.Unmarshal(data, &config); err == nil {
			return &config, nil
		} else {
			return nil, fmt.Errorf("parse %s: %w", path, err)
		}
	}
	return nil, fmt.Errorf("read %s: %w", path, err)
}
```

**After:**

```go
func load(path string) (*Config, error) {
	data, err := os.ReadFile(path)
	if err != nil {
		return nil, fmt.Errorf("read %s: %w", path, err)
	}

	var config Config
	if err := json.Unmarshal(data, &config); err != nil {
		return nil, fmt.Errorf("parse %s: %w", path, err)
	}

	return &config, nil
}
```

Each error returns where it happens, leaving the main path unindented. Blank
lines separate reading the file, parsing it, and returning the result.

## Premature Optimization

Do not trade clarity for micro-optimization on paths that rarely run, such as
startup, CLI argument parsing, and configuration validation. Manual byte loops
save negligible time there while obscuring the validation rules.

Prefer standard library functions like `strings.Cut` and package-level
compiled RE2 regexes (`regexp.MustCompile`) so each rule reads directly. That
clarity also makes it easy to return a distinct error for each invalid field
instead of one generic failure. Optimize only when profiling shows the path is
hot.

**Before:**

```go
func ParseRepo(raw string) (Repo, error) {
	slash := -1
	for i := 0; i < len(raw); i++ {
		c := raw[i]
		if c == '/' {
			if slash != -1 {
				return Repo{}, fmt.Errorf("invalid repository %q", raw)
			}
			slash = i
			continue
		}
		alpha := (c >= 'a' && c <= 'z') || (c >= 'A' && c <= 'Z')
		digit := c >= '0' && c <= '9'
		extra := slash != -1 && (c == '.' || c == '_')
		if !alpha && !digit && c != '-' && !extra {
			return Repo{}, fmt.Errorf("invalid repository %q", raw)
		}
	}
	if slash <= 0 || slash == len(raw)-1 {
		return Repo{}, fmt.Errorf("invalid repository %q", raw)
	}
	return Repo{Owner: raw[:slash], Name: raw[slash+1:]}, nil
}
```

**After:**

```go
var (
	ownerPattern = regexp.MustCompile(`^[A-Za-z0-9-]+$`)
	repoPattern  = regexp.MustCompile(`^[A-Za-z0-9._-]+$`)
)

// ParseRepo validates and parses an "owner/name" repository identifier.
func ParseRepo(raw string) (Repo, error) {
	owner, name, ok := strings.Cut(raw, "/")
	if !ok || strings.Contains(name, "/") {
		return Repo{}, fmt.Errorf(
			"invalid repository %q: expected owner/name",
			raw,
		)
	}
	if !ownerPattern.MatchString(owner) {
		return Repo{}, fmt.Errorf("invalid repository owner %q", owner)
	}
	if !repoPattern.MatchString(name) {
		return Repo{}, fmt.Errorf("invalid repository name %q", name)
	}
	return Repo{Owner: owner, Name: name}, nil
}
```

The revised function splits the input with `strings.Cut`, validates each part
with a compiled RE2 regex, and reports which field failed.

## Inline Closures

Keep inline closures thin, including command handlers and event callbacks. A
long closure buried inside a struct literal or constructor makes both the
wiring and the behavior harder to follow.

Delegate non-trivial work to a named function with explicit parameters. The
closure then handles only wiring, while the named function is easier to read
and test on its own.

**Before:**

```go
c := &cobra.Command{
	Use: "lint",
	RunE: func(cmd *cobra.Command, _ []string) error {
		cfg, err := loadConfig(opts.configPath)
		if err != nil {
			return err
		}
		errs := validate(cfg)
		if len(errs) > 0 {
			_, _ = fmt.Fprint(cmd.ErrOrStderr(), errs)
			return ErrValidationFailed
		}
		return nil
	},
}
```

**After:**

```go
c := &cobra.Command{
	Use: "lint",
	RunE: func(cmd *cobra.Command, _ []string) error {
		return runLint(cmd, opts)
	},
}
```

## Helpers

A little copying is better than a little dependency. Prefer repeating a few
lines over adding a shared helper or package that couples unrelated callers.
Extract a helper when its name clarifies a meaningful operation. Do not split
straightforward code just to make a function shorter.

**Before:**

```go
func validateName(name string) error {
	if isBlank(name) {
		return errors.New("name is required")
	}
	return checkNameLength(name)
}

func isBlank(s string) bool {
	return strings.TrimSpace(s) == ""
}

func checkNameLength(s string) error {
	if utf8.RuneCountInString(s) > maxNameLength {
		return fmt.Errorf("name exceeds %d characters", maxNameLength)
	}
	return nil
}
```

**After:**

```go
func validateName(name string) error {
	if strings.TrimSpace(name) == "" {
		return errors.New("name is required")
	}
	if utf8.RuneCountInString(name) > maxNameLength {
		return fmt.Errorf("name exceeds %d characters", maxNameLength)
	}
	return nil
}
```

The inline checks read top to bottom without jumping between trivial helpers.
By contrast, a helper such as `isUnsafeRune(r)` earns its name because it
groups checks for control, bidi, and line-separator runes.

## Naming

Choose names that describe an operation's effect or a value's role. Match a
name's length to its scope. A short name works across a few lines, while a name
used across a file or package needs more context.

Follow these habits when picking names:

- Avoid names that collide with the problem domain. In a GitHub tool, "issue"
  means a GitHub issue, so name a lint failure `ValidationError` (implementing
  `error`) instead of `Issue`.
- Avoid internal representation jargon. Write `maxDescriptionLength` instead
  of `maxRepoDescriptionRunes`, and make the unit clear at the check (for
  example, `utf8.RuneCountInString`).
- Omit the type from variable names unless two forms of the same value share a
  scope, such as `age` and `ageString`.
- Omit words that the package, type, or method already supplies.
- Use single-letter names only for standard conventions, such as `i` for an
  index, `r` for `io.Reader`, or `w` for `http.ResponseWriter`.
- Name method receivers with one or two letters from the type name, never
  `this` or `self`. Keep the same receiver name on every method of that type.

**Before:**

```go
const maxRepoDescriptionRunes = 350

// Issue describes a lint failure.
type Issue struct {
	Message string
}

func (this *ReportWriter) Flush()      {}
func (p *Project) ProjectName() string { return p.name }

func render() {
	userSlice := loadUsers()
	numUsers := len(userSlice)
	panel := widget.NewWidget()
	display(panel, numUsers)
}
```

**After:**

```go
const maxDescriptionLength = 350

// ValidationError describes a lint failure.
type ValidationError struct {
	Message string
}

func (e ValidationError) Error() string { return e.Message }

func (w *ReportWriter) Flush()  {}
func (p *Project) Name() string { return p.name }

func render() {
	users := loadUsers()
	userCount := len(users)
	panel := widget.New()
	display(panel, userCount)
}
```

## Comments

Give most functions a short comment summarizing what they do. Skip it only when
the function name and signature already make the behavior obvious.

For inline comments, explain intent, ownership, cleanup, or constraints that
the code alone does not show. Skip comments that only restate the next line.

**Before:**

```go
// Read a line, then print output.
```

**After:**

```go
// Wait for input before overflowing history, then stay alive for reconnect.
```

The revised inline comment explains why the code behaves this way instead of
repeating what it does.

## Tests

Place tests for a source file in the matching test file, such as
`server_test.go` for `server.go`.

Use table tests (or parameterized tests) when several cases share the same
test logic and differ only in inputs and expected outputs. Write separate test
functions when cases need custom setup, different assertions, or branching
flags inside the test loop.

In table tests, give each case an explicit name and keep its input next to its
expected result.

```go
tests := []struct {
	name, body string
	status     int
}{
	{
		name:   "created",
		body:   `{"name":"My Project","id":"alpha"}`,
		status: 201,
	},
	{
		name:   "missing display name",
		body:   `{"id":"alpha"}`,
		status: 400,
	},
}
```

Each case names the behavior under test, and each request body sits beside
the status it must produce.
