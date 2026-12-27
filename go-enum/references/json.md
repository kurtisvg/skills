# JSON

Implement `MarshalJSON` and `UnmarshalJSON` when encoding the enum as JSON and
rejecting `null`.

```go
func (s State) MarshalJSON() ([]byte, error) {
	if _, err := ParseState(s.value); err != nil {
		return nil, err
	}
	return json.Marshal(s.value)
}

func (s *State) UnmarshalJSON(data []byte) error {
	var value string
	if err := json.Unmarshal(data, &value); err != nil {
		return err
	}
	parsed, err := ParseState(value)
	if err != nil {
		return err
	}
	*s = parsed
	return nil
}
```

- `MarshalJSON` calls `ParseState`, so `State{}` returns an error.
- `UnmarshalJSON` receives the raw JSON value. Non-string values fail in
  `json.Unmarshal`, while `null` decodes to an empty string that `ParseState`
  rejects.
- `UnmarshalJSON` assigns to the receiver only after parsing succeeds, leaving
  the receiver unchanged on error.
- `encoding/json` does not call these methods for map keys. Maps keyed by the
  enum also need the methods in [Text](text.md).

## Struct Fields

`encoding/json` calls no method for a missing field, so the enum cannot reject
one on its own. Check required fields on the enclosing struct after decoding.

```go
type request struct {
	State State `json:"state"`
}

func decodeRequest(data []byte) (request, error) {
	var r request
	if err := json.Unmarshal(data, &r); err != nil {
		return request{}, err
	}
	if r.State == (State{}) {
		return request{}, errors.New("state is required")
	}
	return r, nil
}
```

Declare an optional field as a pointer. Both `{}` and `{"state": null}` leave
the pointer `nil`, and `omitempty` omits a `nil` pointer on output.

```go
type update struct {
	State *State `json:"state,omitempty"`
}
```

Do not put `omitempty` on a value field of type `State`. `omitempty` does not
omit a zero struct, so encoding fails. Use a pointer or `omitzero`.
