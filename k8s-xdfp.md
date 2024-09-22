## xdfp
E**x**tendable **D**ata **F**usion **P**latform

### Prerequisite 
* [Go](https://go.dev/doc/install)

### Code
```
# config
$HOME/.config/xdfp
    age
       key.txt
    system
       ubuntu.config
       macos.config
       microcloud.config
       multipass.config
       microk8s.config

# git repo
xdfp
    deploy
    platform
        sh
           age.sh
           functions.sh
           main.sh 
        ubuntu
           setup.sh
        macos
           setup.sh
        microcloud
           setup.sh
        multipass
           setup.sh
        microk8s
           setup.sh
    cmd
    internal
    service
Taskfile.yaml
main.go
      
```

### Shell
* [best way to read a config file in bash](https://askubuntu.com/questions/743493/best-way-to-read-a-config-file-in-bash)
* [ServiceWeaver/.../dev/build_and_test](https://github.com/ServiceWeaver/weaver/blob/main/dev/build_and_test)
* [bash-associative-array](https://phoenixnap.com/kb/bash-associative-array)
* [bash manual](https://www.gnu.org/software/bash/manual/html_node/index.html)

### postgres
* [postgres Batch Insert](https://seankhliao.com/blog/12023-12-30-postgres-batch-insert/)

### Tools
* [age A simple, modern and secure encryption tool](https://github.com/FiloSottile/age)


## Platform

### Ubuntu

### macos


### Multipass
* []()
* [A Comprehensive Guide to Multipass: Simplifying Virtual Machine Management](https://dev.to/adityapratapbh1/a-comprehensive-guide-to-multipass-simplifying-virtual-machine-management-b0c)

### Microk8s
* [microk8s.io](https://microk8s.io)
* [Basic Kubernetes install with microk8s](https://university.utopiasync.com/integration-hub/installation-guide/cluster-craft/basic-kubernetes-install-with-microk8s)
* [Basic Kubernetes install with microk8s and NFS storage](https://university.utopiasync.com/integration-hub/installation-guide/cluster-craft/basic-kubernetes-install-with-microk8s-and-nfs-storage)
* [cluster-api-bootstrap-provider-microk8s](https://github.com/canonical/cluster-api-bootstrap-provider-microk8s?tab=readme-ov-file)

### Microk8s addons
* [addon-dns](https://microk8s.io/docs/addon-dns)
* [addon-metallb](https://microk8s.io/docs/addon-metallb)
* [addon-nfs](https://microk8s.io/docs/addon-nfs)
* [addon-gpu](https://microk8s.io/docs/addon-gpu)
* [addon-dashboard](https://microk8s.io/docs/addon-dashboard)

#### Postgres
* [CloudNativePG](https://github.com/cloudnative-pg/cloudnative-pg)
* [Mastering Postgres Database Vertical Scalability with Kubernetes Storage Magic](https://static.sched.com/hosted_files/kccnceu2024/6f/KubeConEU24%20-%20Scaling%20Heights_%20Mastering%20Postgres%20Database%20Vertical%20Scalability%20with%20Kubernetes%20Storage%20Magic.pdf)
* https://cloudnative-pg.io/documentation/1.19/faq/
* [cloudnative-pg.io/documentation/1.19/postgis](https://cloudnative-pg.io/documentation/1.19/postgis/)
* [atalsgo - manage your database schema as code](https://atlasgo.io)


## Glossary
<dl>
<dt>Data Fusion</dt>
<dd>
Data fusion is the joint use of data from multiple sources with the aim of improving the decision-making process. It involves the integration of multiple data sources to generate data that is more informative and synthetic than the original inputs. Data fusion can be used to improve the quality and quantity of data, thereby enhancing the performance of data analysis and interpretation.

For example, in sensor networks, data fusion can be used to combine data from multiple sensors to improve the accuracy of the data. Similarly, in geospatial applications, data fusion techniques can be used to combine data from different sources, such as satellite imagery and ground-based surveys, to create a more comprehensive and accurate map
</dd>
<dt>next</dt>
<dd>next
</dd>
</dl>


## Read
* [Data fusion](https://en.wikipedia.org/wiki/Data_fusion) is the process of integrating multiple data sources to produce more consistent, accurate, and useful information than that provided by any individual data source.
* [Sensor fusion](https://en.wikipedia.org/wiki/Sensor_fusion) is the process of combining [sensor](https://en.wikipedia.org/wiki/Sensor) data or data derived from disparate sources so that the resulting [information](https://en.wikipedia.org/wiki/Information) has less uncertainty than would be possible if these sources were used individually.
* [Everything You Need to Know About Data Fusion](https://ecoagi.ai/topics/Data-Science/data-fusion)
