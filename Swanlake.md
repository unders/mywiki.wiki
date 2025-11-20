### Tools
1. [mise.jdx.dev](https://mise.jdx.dev)
2. [sigstore/cosign](https://github.com/sigstore/cosign)
3. [kro.run](https://kro.run/docs/overview)
4. [cloudflare/gokey](https://github.com/cloudflare/gokey)
4. [daggerverse.dev](https://daggerverse.dev/)

### UI
```
<header>
Swanlake: <menu>
Swanlake: top-secret /console
</header>
```

### SERVICES

### swl-daggerverse

#### swl-tester
```
-> swl-browser
-> swl-help
-> swl-ctrl
-> swl-file-uploader
-> swl-tcp-streamer
-> swl-portal
```
#### swl-browser (1..n)
* [Deno](http://deno.com)
```
-> swl-portal
```

#### swl-ctrl
```-> swl-portal```

#### swl-file-uploader
```-> swl-portal```

#### swl-tcp-streamer
```-> swl-portal```

#### swl-portal (1..n)
```
 -> httpjson
 -> postgres
 -> ducklake
 -> nats/micro/cloudevents
 -> swl-pipeline-manager
 -> swl-nats-manager
 -> swl-app-FOO
 -> swl-access-control-list
```

#### swl-pipeline-manager (1)
```
 -> sqlite
 -> nats/micro/cloudevents
 -> duck lake
 -> endpoint-FOO
 -> swl-access-control-list
 -> 
```

#### swl-nats-manager (1)
```
 -> nats/micro
 -> SQLite ?
```
#### swl-app-deckglmap
* [Deck.gl](http://deck.gl/) -> GeoArrow -> GeoParquet
```
-> ducklake
-> nats/micro
```
