---
name: design-abstraction
description: Use when designing or reviewing APIs, interfaces, types, packages,
  or component boundaries, or when choosing a third-party dependency. Guides
  sketching contracts before implementation, preferring deep abstractions,
  validating input in domain types, and avoiding speculative complexity or
  unmaintained dependencies.
---

# Abstraction Design

An abstraction is code that callers use without knowing how it works, such as a
type, interface, package, or module. A contract is everything a caller must
know to use it correctly: operations and their types, invariants, required call
order, errors, and cleanup duties. This skill uses "interface" only for a
language construct such as an interface type, protocol, or trait.

## Keep Designs Simple

Build only for current requirements and requested extension points. Leave out
operations, options, and abstractions for features that might arrive later.
For example, a requirement for a replaceable backend can justify an interface
before a second implementation exists. A possible future feature alone does
not.

Rely on the defaults of the standard library and existing dependencies. Add
custom configuration or overrides only when a concrete requirement or safety
concern shows the defaults fall short. For example, keep `net/http`'s default
transport instead of adding proxy or pool flags before end users need them. Do
set `http.Client.Timeout`, because the default client has no timeout.

Wait for a concrete requirement before adding auto-detection, fallback
heuristics, or generic hooks. For example, require an explicit `--repo` flag,
and add git-remote detection only when a concrete requirement calls for it.

## Design the Contract First

Start from what the code must do and how callers use it. Before proposing a
type, interface, or package, list the required behavior. Read existing call
sites, or write the calls that new callers will make, instead of fitting
callers to a preconceived type hierarchy.

Before implementing a new abstraction or making major changes to an existing
one, sketch its contract. List the public operations with their inputs and
results, and show how callers use them. The sketch does not require an
interface type, an extra module, or a formal design document.

Present the sketch and cover the details that apply:

- Which existing or new parts of the code call the abstraction.
- The single job that only this abstraction does.
- The invariants it enforces, such as "every ready project has a directory on
  disk".
- Which code creates and closes it, and how its lifetime differs from nearby
  objects.
- Which dependencies it owns versus borrows. It cleans up owned dependencies
  and leaves borrowed ones to their owner.
- Which failures callers must handle.
- Which existing types or operations it replaces, simplifies, or hides.

Use an ownership diagram or a table when relationships are not obvious. Keep
three relationships separate: which code calls an object, which code owns its
data, and which code owns its resources. A reference is not ownership. For
example, a conversation record stores its project ID, but the conversation
does not start, stop, or delete the project.

Suppose project management must support replaceable backends. A proposal could
show this contract in the `project` package:

```go
type Manager interface {
	Create(ctx context.Context, id, name string) (Project, error)
	Get(ctx context.Context, id string) (Project, error)
	Close() error
}
```

Typical use:

```go
// On server startup. The server lends its store to the manager.
projects, err := local.New(ctx, path, storage)
if err != nil {
	return err
}

// ...
// In a request handler.
p, err := projects.Create(ctx, input.ID, input.Name)
// ...
p, err = projects.Get(ctx, id)

// ...
// On server shutdown.
return projects.Close()
```

The local implementation has these ownership relationships:

```mermaid
graph LR
  Server -->|owns| Manager["local.Manager"]
  Server -->|owns| Store["store.Store"]
  Manager -->|borrows| Store
  Manager -->|owns| FS["filesystem handle"]
```

`local.Manager` implements `project.Manager`. The server creates and closes
both the manager and the shared store. The local manager borrows the store and
owns its filesystem handle. This example shows one design. Other designs may
need neither a manager nor an interface.

## Prefer Deep Abstractions

An abstraction is deep when a small contract hides substantial implementation.
An abstraction is shallow when its contract is large relative to the work it
hides, mostly passing calls through. Prefer deep abstractions and avoid
shallow ones.

Callers of a deep abstraction learn little and get a lot. Maintainers change
behavior and fix faults in one place.

Depth is a property of the contract. Inside, you can still build small private
parts with their own tests and replace them separately. Keep those parts out of
the public contract.

**Before:**

```go
type Manager interface {
	InsertMetadata(ctx context.Context, id, name string) error
	CreateDirectory(ctx context.Context, id string) error
	InitRepository(ctx context.Context, id string) error
	MarkReady(ctx context.Context, id string) error
	RemoveDirectory(ctx context.Context, id string) error
	DeleteMetadata(ctx context.Context, id string) error
}
```

**After:**

```go
type Manager interface {
	Create(ctx context.Context, id, name string) (Project, error)
}
```

The first manager is shallow. Each operation forwards one call to the store or
filesystem. Every caller must know the step order and undo earlier steps after
a failure. The second manager is deep. One operation hides the steps, their
order, and failure cleanup.

Ask three questions about a proposed contract:

- Can it expose fewer operations?
- Can its parameters be simpler?
- Can it hide more work? Look for a call sequence that callers must repeat or
  a callback they must supply. Often one operation can replace the sequence,
  or code that already owns those resources can run it.

Keep required safety guarantees intact when you simplify a contract.

Add an abstraction only when it provides a useful contract, has a distinct
lifetime, or isolates required variation. Check each proposed abstraction in
three ways:

- Compare it with direct composition, where callers use existing components
  directly. State the complexity the abstraction removes and the obligations
  it adds.
- Apply the deletion test. Imagine deleting the abstraction. If no caller grows
  more complex and no required guarantee or variation is lost, the boundary
  only forwarded calls. If callers must repeat its work, the abstraction is
  useful.
- Test through the contract the way callers use it. If a test must reach past
  the contract, the abstraction likely has the wrong boundary.

In the project manager example, required variation justifies the interface
because the backend must be replaceable. The filesystem helpers stay private.
A separate directory adapter is not justified until directory code must vary
independently or other code needs its lifecycle logic.

## Package Boundaries

A package boundary is a contract, so apply the same depth checks and deletion
test to it. Keep tightly related code in one package when separating it only
creates pass-through types or exposes internal helpers.

For example, consider a CLI that syncs GitHub settings from a config file. Give
the CLI package (`cmd`) command wiring, flags, and output formatting. Group
GitHub API requests, `Plan`, and `Apply` together in one `internal/github`
package instead of splitting separate `client` and `sync` packages. `Plan` and
`Apply` share one HTTP client and wire types, so splitting them adds a boundary
without meeting a current requirement.

A package with one caller is fine when it hides substantial work. Avoid utility
packages that only collect helpers for a single caller. Keep single-caller
helpers unexported in the calling package until another package needs them.

Declare an interface in the package that owns its concept when the dependency
graph allows it, as `project.Manager` does. Declaring an interface beside its
caller is a common default, not an absolute rule.

## Contract Details

Accept only the inputs that callers control. Set internal fields such as
timestamps, version numbers, or initial state inside the abstraction. Do not
accept fields that the implementation ignores or configuration that duplicates
another value.

Return what callers use. Do not add a result type that only wraps one return
value or repeats values the caller already has.

**Before:**

```go
// Callers set ID and Name. The manager ignores Version and State.
Create(ctx context.Context, p Project) (CreateResult, error)
```

**After:**

```go
Create(ctx context.Context, id, name string) (Project, error)
```

The first operation accepts a whole `Project` even though callers control only
two fields. Its result type only wraps the project. The second accepts those
two fields and returns the project. The manager sets version numbers and
initial state itself.

Separate persistent data from runtime handles when their lifetimes or
guarantees differ. For example, a project record survives a restart, while an
open file handle does not.

Name types for their responsibilities and lifetimes, and name operations for
their effects.

## Domain Types

Push format and range checks into domain types during parsing instead of
building one growing validation function. Give each constrained value, such as
a repository description or schema version, its own type that validates input
when decoded. This makes each rule a type invariant instead of a check that
later code must repeat.

**Before:**

```go
type Config struct {
	Version     string `json:"version"`
	Description string `json:"description"`
}

// Field checks pile up in one growing function.
func ValidateConfig(cfg Config) error {
	// ...
}
```

**After:**

```go
type Config struct {
	Version     Version     `json:"version"`
	Description Description `json:"description"`
}

type Description struct {
	raw string
}

func (d *Description) UnmarshalText(b []byte) error {
	// ParseDescription enforces length and character rules.
	parsed, err := ParseDescription(string(b))
	if err != nil {
		return err
	}
	*d = parsed
	return nil
}

// Version validates input in UnmarshalText the same way.
// ValidateConfig now checks only required fields and cross-field rules.
```

Decoders such as Go's `encoding/json` skip `UnmarshalText` for omitted fields
and JSON `null`, leaving the field unchanged (zero on a fresh struct). Keep
higher-level validation for required fields and rules that span multiple
fields.

## Third-Party Dependencies

Prefer the standard library when it meets the requirement. Every third-party
dependency adds code you must track, update, and audit.

Before adopting a third-party dependency, check that it is not archived or
deprecated and shows active maintenance, such as reviewed fixes or releases.

## After Implementation

- Before handoff, compare the implemented contract and its callers with the
  sketch. Remove operations that no caller uses. Explain any differences from
  the sketch that matter to callers.
- Tell the user which behavior you deferred, and name the concrete requirement
  that would justify adding it.

Passing tests support correctness. They do not prove that an abstraction is
necessary.
