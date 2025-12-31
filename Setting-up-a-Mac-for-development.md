I have written a version of this wiki at a handful of jobs now but I should really have a copy of my own to save effort recreating it between jobs from memory.

## Xcode CLI for compiling

`xcode-select --install`

This step will take some time and block progress on CLI setup, so let's work on other applications for a bit.

## App Setup, While We Wait

### Install Browsers

 - Chrome
 - Firefox

### Dock Configuration

Add Terminal and Activity Monitor to your Dock. Clear out things you won't use.

### Install your IDE

 - This is your show, pick one. Or three.

### Chat applications

Install your corporate chat application

## Git setup

Requires xcode-select to have finished running

```
git config --global user.name "Jason Marshall"
git config --global user.email "jdmarshall@users.noreply.github.com"
git config --global diff.algorithm histogram
git config --global init.defaultbranch main
```

### GitHub/GitLab/Etc

```
ssh-keygen -t ed25519 -C "jdmarshall@users.noreply.github.com" -f ~/.ssh/github
```

edit ~/.ssh/config

```
Host github.com
        User jdmarshall@users.noreply.github.com
        IdentityFile ~/.ssh/github
```

Add github.pub to account configuration.

## ZSH

Terminal -> Settings -> Profiles -> Basic -> Keyboard

Add home -> CTRL-A

Add end -> CTRL-E

## asdf

Install go CLI from https://go.dev/dl/

```
git clone https://github.com/asdf-vm/asdf.git --branch v0.18.0 ~/.asdf
cd ~/.asdf
make

#add asdf to your PATH in .zshrc:
#export PATH="${ASDF_DATA_DIR:-$HOME/.asdf}/shims:$PATH"
source ~/.zshrc
```

## NVM

Alternatively you can use asdf to install these, if you're using other languages like Elixir

```
mkdir ~/.nvm
git clone https://github.com/nvm-sh/nvm.git ~/.nvm
~/.nvm/install.sh
# copy the bit into .zshrc
source ~/.zshrc 
nvm install 18
nvm install 20
nvm install 22
nvm install 24
nvm install 24.6
```

## Elixir, via asdf


### But first, openSSL, arranged the way Erlang likes it

```
git clone https://github.com/openssl/openssl.git
cd openssl
git checkout openssl-3.5
/Configure shared --prefix=/usr/local/opt/openssl@3.5
make
make test
```

### Now back to asdf

```
asdf plugin add erlang
asdf plugin add elixir

export KERL_CONFIGURE_OPTIONS="--with-ssl=/usr/local/opt/openssl@3.5"
asdf install erlang 28.3
asdf install elixir 1.19.4-otp-28
```

### Phoenix LiveView

```
#clone repository

mix deps.get
```