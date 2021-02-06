### 1. Apple Command Line Tools
```
xcode-select --install
```

### 2. Preinstalled
* Vim
* Git

### 3. Git Config

http://git-scm.com/book/en/v2/Customizing-Git-Git-Configuration
```
git config --list
git config --global core.editor vim
git config --global user.name "Anders Törnqvist"
git config --global user.email anders.tornqvist@gmail.com
git config --list
```

### 4 Github Destop
* https://desktop.github.com

### 5. Install 1password
* [Download ](https://1password.com/downloads/mac/)

### 6. SSH  & GitHub 
* [generating-ssh-keys](https://help.github.com/articles/generating-ssh-keys/)
* https://docs.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent
* https://docs.github.com/en/github/authenticating-to-github/adding-a-new-ssh-key-to-your-github-account

````
ls -al ~/.ssh
mkdir ~/.ssh
ssh-keygen -t ed25519 -C "anders.tornqvist@gmail.com"
pbcopy < ~/.ssh/id_ed25519.pub
````

### 7. Track Dotfiles
* [Track dotfiles in Git](https://www.atlassian.com/git/tutorials/dotfiles)

### 8. Install Jetbrains
* [toolbox-app](https://www.jetbrains.com/toolbox-app/)

### 9. Docker
* [docker-for-mac/apple-m1/](https://docs.docker.com/docker-for-mac/apple-m1/)

## Multitasking
* Alt 1: Use Opera workspaces, Tmux & Terminal, Vim & GoLand, Nix and Brew Cask, Nanobox & Docker, in order to do a minimal install on the system.
* Alt 2: Use VMs; Parallels


## References

## Git
* [The best way to store your dotfiles: A bare Git repository](https://www.atlassian.com/git/tutorials/dotfiles)

### VM Parallels
* [using-parallels-desktop-for-mac-1-6-0-with-current-linux-distributions](https://arcanesciencelab.wordpress.com/2020/10/18/using-parallels-desktop-for-mac-1-6-0-with-current-linux-distributions/)
* [parallels-desktop-apple-silicon-mac](https://www.parallels.com/blogs/parallels-desktop-apple-silicon-mac/)
* [Installing Arch Linux OS in Parallels Desktop](https://kb.parallels.com/en/124124)
* [vagrant-parallels/docs/](http://parallels.github.io/vagrant-parallels/docs/)
* [archlinux Parallels_Desktop](https://wiki.archlinux.org/index.php/Parallels_Desktop)

### Nix




### Brew
* [2021/02/05/homebrew-3.0.0](https://brew.sh/2021/02/05/homebrew-3.0.0/)
* [mac-setup/Homebrew/](https://sourabhbajaj.com/mac-setup/Homebrew/)
* [Homebrew/Cask.html](https://sourabhbajaj.com/mac-setup/Homebrew/Cask.html)

### Development

* [Nanobox](https://nanobox.io/)

### Command Line Apps
* [sc-im](https://github.com/andmarti1424/sc-im)

#### Terminal
* Tmux ...

#### VIM
* [How to Do 90% of What Plugins Do (With Just Vim)](https://youtu.be/XA2WjJbmmoM)
* [no_plugins.vim](https://github.com/changemewtf/no_plugins/blob/master/no_plugins.vim)
* [minimal-vim](https://aonemd.me/posts/minimal-vim/)
* [VIM - Minimal Setup Explained](https://www.guckes.net/vim/setup.html)
* [how-to-use-vim-for-frontend-development-2020-edition](https://hackernoon.com/how-to-use-vim-for-frontend-development-2020-edition-dac83yyh)
* [mac-setup/Vim/](https://sourabhbajaj.com/mac-setup/Vim/)
* [vim-go-setup](https://tpaschalis.github.io/vim-go-setup/)
* [vim-tab-madness-buffers-vs-tabs](https://joshldavis.com/2014/04/05/vim-tab-madness-buffers-vs-tabs/)
* [vim.spf13](https://vim.spf13.com/)
* [2019-04-24-vim-as-a-go-ide](https://octetz.com/docs/2019/2019-04-24-vim-as-a-go-ide/)
* [minimalist-vim-config-for-svelte-5a5a0e11c4ec](https://medium.com/@JeffLombardJr/minimalist-vim-config-for-svelte-5a5a0e11c4ec)
* [vimcolors](https://vimcolors.com/?utf8=%E2%9C%93&order=oldest)
* [vim-setup-for-svelte-development](https://codechips.me/vim-setup-for-svelte-development/)
* [spacevim/lang/go](https://spacevim.org/layers/lang/go/)
* [govim/govim](https://github.com/govim/govim)

### GUI Apps
* [The Brain](https://www.thebrain.com/products/thebrain/)

### Docker
* [GoInDocker](https://github.com/dimensi0n/goindock)
* [hub.docker.com/_/archlinux](https://hub.docker.com/_/archlinux)
* [archlinux.org/download/](https://archlinux.org/download/)
* [Bash-it/bash-it-docker](https://github.com/Bash-it/bash-it-docker)
* [docker-exec-how-to-run-a-command-inside-a-docker-image-or-container](https://www.freecodecamp.org/news/docker-exec-how-to-run-a-command-inside-a-docker-image-or-container/)
* [dockerize-your-development-environment-for-nodejs](https://klamser.dev/dockerize-your-development-environment-for-nodejs)

### Guides
* [mac-setup book](https://sourabhbajaj.com/mac-setup/)
* [Yosemite Installation Guide.md](https://gist.github.com/unders/8e8b1f7943029c54f318)