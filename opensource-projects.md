### Links
* [Simple-Go-HTTP-Application](https://github.com/unders/mywiki/wiki/Simple-Go-HTTP-Application)
* [Go-Blog-Engine](https://github.com/unders/mywiki/wiki/Go-Blog-Engine)
* HTTP Reverse Proxy


### flog aka FastLog
* .../flog
* .../
* .../flog/lfmt (format and return io.Reader)
* .../flog/mw (middleware for context)

#### flog.go
```
type Log interface {
   Log(severity Severity, r io.Reader)
}

type Formater interface { 
   String(msg string) *Formater
   Int(msg int) *Formater
   Err(err error) *Formater
}
```

#### See zerolog
````
log.Info().
    Str("foo", "bar").
    Dict("dict", zerolog.Dict().
        Str("bar", "baz").
        Int("n", 1),
    ).Msg("hello world")
```
