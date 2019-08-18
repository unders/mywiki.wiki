### Links
* [Simple-Go-HTTP-Application](https://github.com/unders/mywiki/wiki/Simple-Go-HTTP-Application)
* [Go-Blog-Engine](https://github.com/unders/mywiki/wiki/Go-Blog-Engine)
* HTTP Reverse Proxy


### flog aka FastLog
* .../flog
* .../
* .../flog/lfmt (format a message)

#### flog.go
```
type Log interface {
   Event(r io.Reader)
   Flush() error
   Close() error
}

type Severity string

const (
       Info Severity = "INFO"
)

type Formater interface {
   Severity(s Severity) *Formater
   String(msg string) *Formater
   Int(msg int) *Formater
   Err(err error) *Formater
   Context(ctx context.Context) *Formater

  # io.Reader interface
  Read(p []byte) (n int, err error)
}
```

### Example
```
log.Event(lfmt.Severity(flog.Critical).Err(err))
```

#### See zerolog
* [rs/zerolog](https://github.com/rs/zerolog)

```
log.Info().
    Str("foo", "bar").
    Dict("dict", zerolog.Dict().
        Str("bar", "baz").
        Int("n", 1),
    ).Msg("hello world")
```
