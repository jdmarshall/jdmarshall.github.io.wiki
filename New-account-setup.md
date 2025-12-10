## Bootstrapping notes for a new OS X login

### Git setup

```
git config --global user.name "Jason Marshall"
git config --global user.email "jdmarshall@users.noreply.github.com"
git config --global diff.algorithm histogram
git config --global init.defaultbranch main
```

### NVM 

```
mkdir ~/.nvm
git clone https://github.com/nvm-sh/nvm.git ~/.nvm
# copy the bit into .zshrc
source ~/.zshrc 
nvm install 18
nvm install 20
nvm install 22
nvm install 24
nvm install 24.6
```

### ZSH

Terminal -> Settings -> Profiles -> Basic -> Keyboard

Add home -> CTRL-A

Add end -> CTRL-E
