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
    cloudmanager
        SQLite (singleton), rpc/gob
    informer/snitcher
        SQLite (singleton), rpc/gob
    system
        GET, /config/<service-name>
        SQLite (singleton), rpc/gob
internal
dagger
Taskfile.yml
task
    rootTask.yml
    cmdTask.yml
go.mod
work.go
```