# Ruby On Rails

[TOC]

## Installing `rbenv`

[rbenv](https://github.com/rbenv/rbenv#basic-github-checkout), [ruby-build](https://github.com/rbenv/ruby-build#readme)

```bash
git clone https://github.com/rbenv/rbenv.git ~/.rbenv
cd ~/.rbenv && src/configure && make -C src
echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.zshrc
~/.rbenv/bin/rbenv init
echo 'eval "$(rbenv init -)"' >> ~/.zshrc

# install ruby-build
mkdir -p "$(rbenv root)"/plugins
git clone https://github.com/rbenv/ruby-build.git "$(rbenv root)"/plugins/ruby-build

# test if all ok
curl -fsSL https://github.com/rbenv/rbenv-installer/raw/master/bin/rbenv-doctor | bash
```

### Usage

```bash
rbenv install --list                 # lists all available versions of Ruby
rbenv install 2.2.0                  # installs Ruby 2.2.0 to ~/.rbenv/versions
```