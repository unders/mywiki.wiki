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
app
    cloudmanager
       app_cloudmanager_main.go
        SQLite (singleton), rpc/gob
    informer/snitcher
        app_informer_main.go
        SQLite (singleton), rpc/gob
    system
        app_system_main.go
        GET, core.system:4000/config/<service-name>
        SQLite (singleton), rpc/gob
cmd
internal
dagger
Taskfile.yml
task
    rootTask.yml
    cmdTask.yml
go.mod
work.go
```