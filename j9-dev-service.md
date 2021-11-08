### Name
#### Webcat 

```
webcat ws
webcat vault
webcat docker
webcat cloud
webcat edge
webcat rpc

funcbox/webcat/cmd/webcat
funcbox/webcat/cmd/vault
funcbox/webcat/cmd/docker
funcbox/webcat/cmd/edge
funcbox/webcat/cmd/cloud { gcp, cloudflare}
funcbox/webcat/cmd/rpc
funcbox/webcat/cmd/ws { dotfiles sync, }


funcbox/webcat/vault
funcbox/webcat/docker
funcbox/webcat/edge/
funcbox/webcat/cloud/gcp
funcbox/webcat/cloud/cloudflare{ worker, pages}
funcbox/webcat/net/rpc
funcbox/webcat/net/rpc.Error
funcbox/webcat/ws/dotfiles
```

### Env
* `J9_WORKSPACE=~/workspace`
* `J9_WORKSPACE_DEFAULT_PROJECT=<git-project>`

### ~/.bashrc
```
PATH=$J9_WORKSPACE/bin:$PATH

alias j9d='j9.dotfiles'
alias j9w='j9.workspace'
alias j9c='j9.container'
alias j9e='j9.edge'  funcbox/crow
alias j9f='j9.faas'  funcbox/cat

alias fbd='funcbox.dotfiles'
alias fbw='funcbox.workspace'
alias fbc='funcbox.container'
alias fbe='funcbox.edge'
alias fbf='funcbox.faas'
```

#### Names
* `j9`, `j9/dotfiles`, `j9/workspace`, `j9/container`, `j9/edge`, `j9/faas`, 


### Directory
```
~/workspace
  + bin (global binaries)
  + vault (GCP cloud storage, CMEK key..., Github secrets)
  + src
      + dotfiles (github.com/j9/dotfiles)
      + workspace (github.com/j9/workspace)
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
           + workspace 
              main.go { workspace install, workspace ws, workspace vault, }
      + container (github.com/j9/container)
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
         + bin
            build.sh
            env.sh
      + edge (github.com/j9/edge)
          + deploy
          + web  (svelte web apps deployed to Cloudflare Pages and Workers)
          + faas (API && DB for local development)
      + faas (github.com/j9/faas) * private
          + deploy
             <app-1>
                + build
                + CI
                + test 
          + service
          + component
      + j9 (github.com/j9/j9)
```

 


# `ws` commands
```
j9w help                           - show help  
j9w version                        - show version

j9w cd                             - cd to default git project; $WORKSPACE_DEFAULT_PROJECT=<git-project>
j9w cd <git-project>               - cd to specified git project

j9w vault                          - store crypted data for each git project
j9w vault -p=<git-project>/<path>
j9w vault -p=github.com/devbox/j9/service/site-name>
j9w vault -p=github.com/devbox/ws
```

# `j9e` commands inside docker folders
```
j9e deploy

j9e web sveltekit
j9e web sveltekit static
j9e web sveltekit blog
j9e web sveltekit doc

j9e faas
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

# Links
* [developers.cloudflare.com/docs-engine](https://developers.cloudflare.com/docs-engine/)
* [denoflare.dev](https://denoflare.dev)
* [practicaltypography](https://practicaltypography.com)