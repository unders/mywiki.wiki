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
   Log(ctx contex.Context, severity Severity, log io.Reader)
}
```