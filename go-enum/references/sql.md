# SQL

Implement `sql.Scanner` and `driver.Valuer` when storing the enum in a
database so SQL struct scanners can map enum columns directly.

```go
// Scan implements sql.Scanner.
func (s *State) Scan(value any) error {
	var text string
	switch value := value.(type) {
	case string:
		text = value
	case []byte:
		text = string(value)
	default:
		return fmt.Errorf("cannot scan state from %T", value)
	}
	parsed, err := ParseState(text)
	if err != nil {
		return err
	}
	*s = parsed
	return nil
}

// Value implements driver.Valuer.
func (s State) Value() (driver.Value, error) {
	if _, err := ParseState(s.value); err != nil {
		return nil, err
	}
	return s.value, nil
}
```

- Accept strings and byte slices in `Scan`, and reject every other type. A
  database `NULL` arrives as Go `nil`, so the default branch rejects it unless
  the domain explicitly allows `NULL`.
- Assign to the receiver in `Scan` only after `ParseState` succeeds so a
  failed read leaves the receiver unchanged.
- Call `ParseState` in `Value` so database writes reject the zero value.
- Keep column constraints in the database, such as a `CHECK` constraint. The
  Go type does not replace them.
