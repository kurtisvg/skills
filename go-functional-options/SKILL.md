---
name: go-functional-options
description: Use when designing or reviewing a Go constructor that has
  optional settings, or when adding functional options such as
  `WithTimeout`. Guides the option type, defaults, validation, and when to
  use ordinary parameters instead.
---

# Go Functional Options

Use this pattern to avoid long lists of positional arguments. Without it,
every caller passes a value for each optional setting. With it, callers pass
only the settings they change, and adding a new option does not break existing
callers.

**Before:**

```go
server, err := NewServer("localhost", 8080, 0, nil, 0)
```

**After:**

```go
server, err := NewServer("localhost", 8080, WithTimeout(5*time.Second))
```

In the first call, readers cannot tell what each value means or whether `0`
and `nil` select a default. In the second call, the changed setting has a
name, and the other settings keep their defaults.

## When to Use

Use this pattern when all of these hold:

- The settings are optional, and each one has a sensible default.
- The function is part of an API that other packages call.
- There are three or more optional settings, or a current requirement calls
  for adding more settings.

Skip this pattern in two cases:

- Pass required values (such as `host` and `port`) as ordinary parameters
  before the options. An option that every caller must pass hides a
  requirement from the compiler.
- Use ordinary parameters when there are only one or two optional settings.
  The pattern adds a type and a function for each setting.

Prefer functional options over an exported options struct, such as
`ServerOptions{Timeout: 5 * time.Second}`. A struct cannot distinguish an
unset field from a zero value. Suppose a timeout of `0` means "no timeout" and
the default is 30 seconds. The constructor cannot tell `Timeout: 0` from a
field the caller left unset.

## Define the Options

```go
// config holds the optional settings of NewServer.
type config struct {
	timeout  time.Duration
	logger   *slog.Logger
	maxConns int
}

// Option changes one optional setting of NewServer.
type Option func(*config) error

// WithTimeout sets the request timeout. A timeout of 0 disables the
// limit. The default is 30 seconds.
func WithTimeout(timeout time.Duration) Option {
	return func(c *config) error {
		if timeout < 0 {
			return fmt.Errorf("timeout must not be negative: %v", timeout)
		}
		c.timeout = timeout
		return nil
	}
}

// WithLogger sets the logger. The default is slog.Default().
func WithLogger(logger *slog.Logger) Option {
	return func(c *config) error {
		if logger == nil {
			return errors.New("logger must not be nil")
		}
		c.logger = logger
		return nil
	}
}

// WithMaxConns sets the maximum number of open connections. The default
// is 100.
func WithMaxConns(maxConns int) Option {
	return func(c *config) error {
		if maxConns <= 0 {
			return fmt.Errorf("maxConns must be positive: %d", maxConns)
		}
		c.maxConns = maxConns
		return nil
	}
}

// NewServer returns a server that listens on host and port.
func NewServer(host string, port int, opts ...Option) (*Server, error) {
	c := config{
		timeout:  30 * time.Second,
		logger:   slog.Default(),
		maxConns: 100,
	}
	for _, opt := range opts {
		if err := opt(&c); err != nil {
			return nil, err
		}
	}

	return &Server{
		host:     host,
		port:     port,
		timeout:  c.timeout,
		logger:   c.logger,
		maxConns: c.maxConns,
	}, nil
}
```

- Apply options to an unexported settings struct (such as `config`), not to
  `Server`, so callers cannot mutate a `Server` after construction.
- Declare `type Option func(*config) error` when any option can reject its
  value, or `type Option func(*config)` when none validate. When a package has
  options for several constructors, name each type for its constructor (such as
  `ServerOption`).
- Name each option function `With` followed by the setting, and state its
  default in the doc comment.
- Set every default in the constructor before applying options so a call with
  no options returns a usable object.
- Apply options in the order passed so a later option overrides an earlier
  one.
- Validate each option value inside the returned option function, and return
  the first error from the constructor. Validate in the constructor after the
  loop only for rules that span multiple settings.

## Testing

Test through the constructor. Observe each setting through the `Server`'s
behavior, or through its fields in a same-package test:

- A call without options uses every default.
- Each option changes its own setting and no other.
- When callers pass an option twice, the later value wins.
- The constructor returns an error for each invalid value.
