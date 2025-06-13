### Tools
* [mise CID](https://mise.jdx.dev/continuous-integration.html)
* [mise secrets](https://mise.jdx.dev/environments/secrets.html)

```
|---------------|
|     STACK     |
|---------------|
| system (apps) |
|---------------|
|    Kubernetes |
|---------------|
|      platform |
|---------------|
|            OS |     
|---------------|
```

```
gitHub.com/funcbox/gorun 

sh
stack
    stackairgapdesktop
platform
    desktop
    onprem
    gcp
    aws
    azure
k8s
    k3s
    ranger
    gke
system
    full
        sysfull_config.toml
    small
        syssmall_config.toml
template
    gotmplgrpc
        component
    gotmplhttphtml
    gotmplrpcgob
    gotmplhttpjson
    gotmplcmdline
    helmtmplsvc
    systemtmpl
cmd
    cloudmanager (singleton)
        component
            internal
            cloudmanager_component.go
            cloudmanager_component_config.go
        cloudmanager_main.go
        SQLite, rpc/gob
    informer (singleton)
        informer_main.go
        SQLite, rpc/gob
    system (singleton)
        system_main.go
        GET, core.system:4000/config/<service-name>
        SQLite, rpc/gob
    portal
       /grpc
       /httpjson
       /{*} (http html)
       
internal
    rpc
        gob/
        json/
        proto
dagger
Taskfile.yml
task
    rootTask.yml
    cmdTask.yml
go.mod
work.go
```

## Links

### SQLite
* [sqlitebrowser.org](https://sqlitebrowser.org)
* [highperformancesqlite.com](https://highperformancesqlite.com)
* [sqlitetutorial.net](https://www.sqlitetutorial.net)
* [sqlitetutorial.net/sqlite-go/](https://www.sqlitetutorial.net/sqlite-go/)
* [SQLite as a document database](https://dgl.cx/2020/06/sqlite-json-support)
* [simple-graph](https://github.com/dpapathanasiou/simple-graph)

### DuckDB
* [Airport for DuckDB](https://airport.query.farm)

### Go RPC
* [Go RPC over TLS](https://gist.github.com/artyom/6897140)
* [secure-grpc-over-mtls-using-go](https://liambeeton.com/programming/secure-grpc-over-mtls-using-go)

## Security
* [FiloSottile/mkcert](https://github.com/FiloSottile/mkcert)
* [mkcert example - TLS server connection example](https://gist.github.com/aricart/6b7d77cf7b494fd25b091f134f76513c)