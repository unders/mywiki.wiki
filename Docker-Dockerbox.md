# Dockerbox  - `dbox`

### Env
* `DOCKER_BOX_WORKSPACES=~/workspaces`
* `DOCKER_BOX_DEFAULT_WORKSPACE=<workspace-name>`

### Workspaces

Example
```
PATH=~/workspaces/bin

~/workspaces
  + bin (global binaries)
  + functionbox
       + vault
       + src
          + dockerbox  (single repo)
             + dockerfile
                slim
                languages
                base
                workspace
                dbox
                tools
                backup (syncthing)
                experimental
             + cmd (code that is or creates CLI programs, but is GITable)
                dbox.sh
                build.sh
                env.sh
          + j9  (monorepo)
  + <hobby>
  + <client-x>
  + <client-y>
```


Structure
```
~/workspaces
  + <your-dockerbox-worspacep-name>
     + vault (secure vault)
     + src (git monorepos or repos...)
        + dockerfile
          <dockerfile-name-1>
          <dockerfile-name-2>          
     + bin
         build.sh 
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
source ~/.dockerbox/functions/dbox.sh
```



```


# `dbox` commands inside computer
```
dbox
dbox help
dbox version

dbox ws 
dbox ws <workspace>
dbox ws list
dbox ws create
```

# `dbox` commands inside docker folders
```
dbox deploy

dbox sveltekit
dbox sveltekit static
dbox sveltekit blog
dbox sveltekit doc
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
* [Vim presentations](https://github.com/tjdevries/config_manager/tree/master/presentations)
* [nvim-lua-guide](https://github.com/nanotee/nvim-lua-guide)

## Lua
* [Learn Lua in Y minutes](https://learnxinyminutes.com/docs/lua/)
* [lua_design_principles](https://github.com/tjdevries/config_manager/blob/master/presentations/lua_design_principles/presentation.md)
* [Programming in Lua (first edition)](https://www.lua.org/pil/contents.html)

# Vim