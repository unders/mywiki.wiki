### Apple Command Line Tools
```
xcode-select --install
```

### Nix
* [zero-to-nix](https://zero-to-nix.com)

```
xx
```

### Git Config
* [Customizing-Git-Git-Configuration](http://git-scm.com/book/en/v2/Customizing-Git-Git-Configuration)

```
git config --list
git config --global core.editor vim
git config --global user.name "Anders Törnqvist"
git config --global user.email anders.tornqvist@gmail.com
git config --list
```


### Programs
* [Github Destop](https://desktop.github.com)
* [1Password](https://1password.com/downloads/mac/)
* [Jetbrains Toolbox](https://www.jetbrains.com/toolbox-app/)
* [Docker Desktop on Mac](https://docs.docker.com/docker-for-mac/apple-m1/)


### SSH & GitHub 
* [generating-ssh-keys](https://help.github.com/articles/generating-ssh-keys/)
* [generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent](https://docs.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
* [adding-a-new-ssh-key-to-your-github-account](https://docs.github.com/en/github/authenticating-to-github/adding-a-new-ssh-key-to-your-github-account)

````
ls -al ~/.ssh
mkdir ~/.ssh
ssh-keygen -t ed25519 -C "anders.tornqvist@gmail.com"
pbcopy < ~/.ssh/id_ed25519.pub
````

### Links
* [Macbook-M1-Install](https://github.com/unders/mywiki/wiki/Macbook-M1-Install)