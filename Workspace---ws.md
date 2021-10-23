Workspace  - `ws`

### Env
* `J9_WORKSPACE=~/workspace`
* `J9_WORKSPACE_DEFAULT_PROJECT=<git-project>`

### ~/.bashrc
```
PATH=$J9_WORKSPACE/bin:$PATH

alias j9d='j9.dotfiles'
alias j9w='j9.workspace'
alias j9c='j9.container'
alias j9e='j9.edge'
alias j9f='j9.faas'
```

#### Names
* `9/dotfiles`, `j9/workspace`, `j9/container`, `j9/edge`, `j9/faas`, 


### Directory
```
~/workspace
  + bin (global binaries)
  + vault
  + src
      + dotfiles (github.com/j9/dotfiles)
      + devbox (github.com/j9/devbox)
        + bin (magefiles)
           mage.go
           ws.go
           install.go
           vault.go
        + pkg
           + os
           + ws
           + vault
        + cmd
           + devbox 
              main.go { devbox install, devbox ws, devbox vault, }
      + dockerbox (github.com/j9/dockerbox)
         + dockerfile
            slim (bash-it)
            golang
            lua
            node
            deno
            languages
            base
            web
            dbox
            tools
            backup (syncthing)
            experimental
         + bin (code that is or creates CLI programs, but is GITable)
            dbox.sh
            build.sh
            env.sh
      + edge (github.com/j9/edge)
          + web
          + faas (API and DB for local development)
      + faas (github.com/j9/faas)
      + j9 (git repo)
      + functionbox (git repo)
```

 


# `ws` commands
```
ws help                           - show help  
ws version                        - show version

ws cd                             - cd to default git project; $WORKSPACE_DEFAULT_PROJECT=<git-project>
ws cd <git-project>               - cd to specified git project

ws vault                          - store crypted data for each git project
ws vault -p=<git-project>/<path>
ws vault -p=github.com/devbox/j9/service/site-name>
ws vault -p=github.com/devbox/ws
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