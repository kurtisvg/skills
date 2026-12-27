---
name: go-enum
description: Use when designing or reviewing Go enums with validated parsing
  and serialization, or when replacing magic strings that have a fixed set of
  values. Guides a struct-based enum type that rejects unknown values in text,
  JSON, and SQL.
---

# Go Enums

Use this pattern to avoid magic strings. A magic string is a literal, such as
`"ready"`, that code compares or stores directly. The compiler cannot check
its spelling, so a typo fails only at runtime.

**Before:**

```go
if p.State == "raedy" { // Compiles, and is never true.
```

**After:**

```go
if p.State == StateReady {
```

With this pattern, the compiler checks predefined values, and boundary methods
reject unknown strings where they enter the program. Use it when a value has a
fixed set of spellings and needs validated construction. Do not use it for an
open-ended string.

## Define the Type

Use a small struct with an unexported string field. A named string type is not
enough, because callers can still build any value with a conversion such as
`State("unknown")`. With an unexported field, other packages can obtain a
`State` only from a predefined value or the parser.

```go
// State describes a project's lifecycle. Use ParseState to create one.
type State struct{ value string }

// Predefined states are shared values. Callers must not reassign them.
var (
	StateReady    = State{value: "ready"}
	StateDeleting = State{value: "deleting"}
)

// ParseState accepts only recognized states, with exact spelling.
func ParseState(value string) (State, error) {
	switch value {
	case "ready", "deleting":
		return State{value: value}, nil
	default:
		return State{}, fmt.Errorf("invalid state %q", value)
	}
}

func (s State) String() string { return s.value }
```

Provide one parser that accepts only recognized spellings. Compare the input
against literal strings, not the predefined variables, because callers could
reassign a package variable.

Use `String()` for logs and messages. It returns the stored value without
validation, so it returns an empty string for the zero value. Serialize the
enum through the boundary interfaces below instead.

Predefined values are variables, not constants, so treat them as read-only. If
callers need bindings that cannot be reassigned, expose functions that return
the values.

Go still allows `State{}` without calling the parser. Document whether the
zero value is valid. Unless the domain permits it, reject the zero value when
serializing or persisting the enum.

## Validate at Each Boundary

A boundary is anywhere code reads the enum from another representation or
writes it out, such as JSON or a database column. Implement only the
boundaries that the type uses. Every boundary follows three rules:

- Call `ParseState` in each boundary method instead of repeating the list of
  valid spellings.
- Validate on output as well as on input, so serialization rejects the zero
  value.
- Assign to the receiver only after parsing succeeds.

Choose interfaces from how the enum is used. Each reference is independent, so
read each one that applies:

- Text encoding (flags, YAML, XML, map keys, or JSON strings): implement
  `encoding.TextMarshaler` and `encoding.TextUnmarshaler` in
  [Text](references/text.md).
- JSON encoding that rejects `null`: implement `json.Marshaler` and
  `json.Unmarshaler` in [JSON](references/json.md).
- Database storage: implement `sql.Scanner` and `driver.Valuer` in
  [SQL](references/sql.md).

With only the text interfaces, `encoding/json` accepts `null` without error,
because it does not call `UnmarshalText` for `null`.

## Testing

Test these cases for each boundary that you implement:

- Each valid spelling survives a round trip.
- Input rejects an unknown spelling, an empty string, and a spelling with the
  wrong case.
- The receiver stays unchanged after each rejected input.
- Output returns an error for the zero value.
- JSON input rejects `null`, and database input rejects SQL `NULL` and values
  of other types.

## Refactoring

Preserve existing JSON and database spellings during refactors. Keep the
implementation specific to each enum rather than introducing a generic
framework.
