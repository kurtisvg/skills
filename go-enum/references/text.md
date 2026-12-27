# Text

Implement `MarshalText` and `UnmarshalText` when encoding the enum as text.
Encoders for flags, YAML, and XML call these methods. `encoding/json` calls
them for map keys, and for JSON strings when the type has no JSON methods, but
not for `null`. To reject `null`, read [JSON](json.md).

```go
func (s State) MarshalText() ([]byte, error) {
	if _, err := ParseState(s.value); err != nil {
		return nil, err
	}
	return []byte(s.value), nil
}

func (s *State) UnmarshalText(text []byte) error {
	parsed, err := ParseState(string(text))
	if err != nil {
		return err
	}
	*s = parsed
	return nil
}
```

`MarshalText` calls `ParseState`, so `State{}` returns an error. The
unexported field prevents other packages from setting an arbitrary string, but
it does not prevent `State{}`. Validating on output closes that gap.

`UnmarshalText` assigns to the receiver only after `ParseState` succeeds, so a
failed call leaves the receiver unchanged.
