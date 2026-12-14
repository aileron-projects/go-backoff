<!-- markdownlint-disable MD013 MD033 MD041 -->

<div align="center">

[![Release](https://img.shields.io/github/v/release/aileron-projects/go-backoff?sort=semver)](https://github.com/aileron-projects/go-backoff/releases)
[![Reference](https://pkg.go.dev/badge/github.com/aileron-projects/go-backoff.svg)](https://pkg.go.dev/github.com/aileron-projects/go-backoff)
[![Test](https://github.com/aileron-projects/go-backoff/actions/workflows/test.yaml/badge.svg)](https://github.com/aileron-projects/go-backoff/actions/workflows/test.yaml)
[![Wiki](https://img.shields.io/badge/-DeepWiki-grey?logo=github)](https://deepwiki.com/aileron-projects/go-backoff)
[![Insights](https://img.shields.io/badge/-OSS%20Insights-grey?logo=github)](https://deps.dev/go/github.com%2Faileron-projects%2Fgo-backoff)

</div>

# go-backoff

**Backoff algorithm implementations for Go. Zero dependencies.**

## Features

- Six backoff algorithms: fixed, random, linear, polynomial, exponential, and Fibonacci
- Offset, upper limit, and jitter support
- Stateless `Attempt(n)` that returns the n-th duration without sleeping
- `Retryer` with max retry count, max elapsed time, and `context.Context` support

## Installation

```sh
go get github.com/aileron-projects/go-backoff
```

Requires Go 1.26 or later (see [go.mod](./go.mod)).

## Quick start

### Calculate backoff durations

Create a backoff from its config. Zero-value fields fall back to defaults,
so set only the fields you need.

```go
bo, err := (&backoff.LinearConfig{
    Coeff: 5 * time.Millisecond,
    Limit: 20 * time.Millisecond,
}).New()
if err != nil {
    log.Fatal(err)
}

for n := range 6 {
    fmt.Println(n, bo.Attempt(n)) // 0s, 5ms, 10ms, 15ms, 20ms, 20ms
}
```

`Attempt(n)` returns `0` for `n <= 0`.

### Retry a function

```go
bo, err := (&backoff.ExponentialConfig{
    Coeff:  100 * time.Millisecond,
    Limit:  10 * time.Second,
    Jitter: backoff.FullJitter,
}).New()
if err != nil {
    log.Fatal(err)
}

r := backoff.NewRetryer(bo)
r.MaxRetry = 5 // Up to 5 retries (6 calls in total). Default is 0 (no retry).
r.MaxElapsedTime = 30 * time.Second

err = r.RunContext(ctx, func(n *backoff.Notify) error {
    if err := doSomething(ctx); err != nil {
        return err // Retried after backoff.Attempt(n.RetryCount()+1).
    }
    n.Success() // Stop retrying. RunContext returns nil.
    return nil
})
```

The first call runs immediately. The function controls retrying through `*backoff.Notify`:

| Method         | Effect                                                                  |
| :------------- | :---------------------------------------------------------------------- |
| `Success()`    | Stop retrying. `RunContext` returns `nil`.                              |
| `Stop()`       | Stop retrying. `RunContext` returns `ErrStopped` and the errors so far. |
| `RetryCount()` | `0` for the first call, `n` for the n-th retry.                         |

## Algorithms

`n` is the attempt number. `delta` (everything except `offset`) is capped so that
the result does not exceed `Limit`.

| Algorithm   | Config              | Duration (without jitter)          |
| :---------- | :------------------ | :--------------------------------- |
| Fixed       | `FixedConfig`       | `interval`                         |
| Random      | `RandomConfig`      | `offset + random(limit - offset)`  |
| Linear      | `LinearConfig`      | `offset + coeff * n`               |
| Polynomial  | `PolynomialConfig`  | `offset + coeff * n^exponent`      |
| Exponential | `ExponentialConfig` | `offset + coeff * base^n`          |
| Fibonacci   | `FibonacciConfig`   | `offset + coeff * fibonacci(n)`    |

See [GoDoc](https://pkg.go.dev/github.com/aileron-projects/go-backoff) for each config's fields,
defaults, and valid ranges. `New()` returns an error for out-of-range values.

### Jitter

Linear, polynomial, exponential, and Fibonacci accept `Jitter` in `[0.0, 1.0]`:

```txt
d = offset + (1 - jitter) * delta + random(jitter * delta)
```

`0.0` is no jitter and `1.0` is full jitter. Predefined constants such as
`backoff.NoJitter`, `backoff.HalfJitter`, and `backoff.FullJitter` are available.

## Error handling

Errors returned by `Retryer.Run` and `Retryer.RunContext` wrap all errors returned
by the function, plus the reason retrying ended.

```go
switch {
case err == nil:
    // Success() was called.
case errors.Is(err, backoff.ErrStopped):
    // Stop() was called.
case errors.Is(err, backoff.ErrMaxRetry):
    // MaxRetry was reached.
case errors.Is(err, backoff.ErrTimeout):
    // MaxElapsedTime was reached.
case errors.Is(err, context.Canceled), errors.Is(err, context.DeadlineExceeded):
    // ctx was done (RunContext only).
}
```

`MaxElapsedTime` and `ctx` are checked only while waiting for the next attempt.
They do not interrupt a running function.

## Docs & Examples

- [GoDoc](https://pkg.go.dev/github.com/aileron-projects/go-backoff)
- [example_test.go](./example_test.go)
- [examples/](./examples/): one program per algorithm (writes a CSV of durations), and [examples/retry/](./examples/retry/) for `Retryer`

Benchmarks are in [benchmark_test.go](./benchmark_test.go). Run them with `go test -bench . -benchmem`.

## References

- [cenkalti/backoff](https://github.com/cenkalti/backoff)
- [avast/retry-go](https://github.com/avast/retry-go)
