### UI
```
<header>
Swanlake: top-secret /console
</header>
```

### SERVICES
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
* [Deck.gl](http://deck.gl/) -> GeoArrow -> GeoParquet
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

### swl-pipeline-manager
```
 -> sqlite
 -> nats/micro/cloudevents
 -> duck lake
 -> endpoint-FOO
 -> swl-access-control-list
 -> 
```