# Dockerbox  - `dbox`

### Env
* `DOCKER_BOX_WORKSPACES=~/workspaces`

### Workspaces


```
~/workspaces
  + <workspace-name>
     + vault (secure vault)
     + src (git monorepos or repos...)
     + bin 
  + <workspace-name>
     + vault (secure vault)
     + src (git monorepos or repos...)
     + bin
```
 
### ~/.bashrc
```
source ~/dockerbox/src/functions/dbox.sh
```

### ~/dockerbox
```
$ cd ~/
$ git clone github.com/dockerbox/dockerbox
$ cd dockerbox/bin

~/.dockerbox/vault
~/dockerbox
  + src  (git repo)
      + functions
          dbox.sh
      + dockerfile
         slim
         languages
         base
         workspace
         post.mp
         tools
         backup (syncthing)
         experimental
      + db
         workspaces 
          <workspace-name>:default 
  + bin
      build.sh
      env.sh
```


# `dbox` commands
```
dbox ws list
dbox ws <workspace> | $DOCKER_BOX_WORKSPACE
dbox ws create

dbox deploy (replaces post.mp)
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
2. [webinstall.dev](https://webinstall.dev)

## Docker
* [goindock](https://github.com/dimensi0n/goindock)
* [Use Docker compose for mapping workspace as volumes](https://docs.docker.com/storage/volumes/)

## Neovim
* [Top 5 Neovim 0.5 Plugins for Developers | 2021](https://youtu.be/P9jB7mz2Ax4)

# Vim