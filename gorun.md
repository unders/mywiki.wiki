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
internal
dagger
Taskfile.yml
task
    RootTask.yml
    cmdTask.yml
go.mod
work.go
```