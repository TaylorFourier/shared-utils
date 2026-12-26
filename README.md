# shared-utils

Small Go helpers shared by Brightpath services.

- `retry`: exponential backoff.
- `money`: rounding and formatting in cents.
- `hash`: password hashing.

## Examples

Each snippet goes inside a function that returns `error`. Import the package
you use from `github.com/brightpath-developer/shared-utils/<package>`.

### Retry a temporary failure

With `time` imported and `send` a `func() error`, try up to three times.
The first retry waits 100 ms and the second waits 200 ms.

```go
if err := retry.Do(3, 100*time.Millisecond, send); err != nil {
	return err
}
```

### Format an amount

```go
cents := money.Round(12.50)
fmt.Println(money.Format(cents)) // $12.50
```

### Check a password

Pass the bytes returned by `Password` as the first argument to `Check`.

```go
stored, err := hash.Password(password)
if err != nil {
	return err
}
if !hash.Check(stored, candidate) {
	return errors.New("invalid password")
}
```
