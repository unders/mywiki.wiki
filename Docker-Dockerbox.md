# Dockerbox  - `dbox`


### Workspace
```
DOCKER_BOX_WORKSPACE =~/workspace

~/workspace/vault
~/workspace/src (git monorepos or repos...)
~/workspace/bin

~/workspace2/.env - DOCKER_BOX_WORKSPACE =~/workspace2 
~/workspace2/vault
~/workspace2/src (git monorepos or repos...)
~/workspace2/bin
```
 
### ~/.bashrc
```
source ~/dockerbox/src/cmd/dbox.sh
source ~/dockerbox/src/cmd/post.mp.sh
```

### ~/dockerbox
```
$ cd ~/
$ git clone github.com/dockerbox/dockerbox
$ cd dockerbox
$ ./src/cmd/init.sh

~/dockerbox
  + src  (git repo)
      + cmd
          init.sh
          build.sh
          dbox.sh
          post.mp.sh
      + dockerfile
         slim
         languages
         base
         workspace
         tools
         backup (syncthing)
         experimental
      + db
         workspaces

  + vault
  + bin
      build.sh symlink to build.sh
```


# `dbox` commands
```
dbox ws list
```

# Images
## Work
1. [bash-it-docker](https://github.com/Bash-it/bash-it-docker)

## Scratch
1. [bash-it-docker](https://github.com/Bash-it/bash-it-docker)

## Tools
1. [bash-it-docker](https://github.com/Bash-it/bash-it-docker)


# Installers
1. [base docker container bash-it-docker ](https://github.com/Bash-it/bash-it-docker)
2. [Use Docker compose for mapping workspace](https://docs.docker.com/storage/volumes/)
2. [webinstall.dev](https://webinstall.dev)