## Ubuntu 12.04

### Prerequisites

#### Setting up the database

Pants requires PostgreSQL 9.3 (or higher), but unfortunately, Ubuntu 12.04 (Precise) only :ship:'s with PostgreSQL 9.1. Having said that, the PostgreSQL development group [maintains an APT repository](https://wiki.postgresql.org/wiki/Apt) containing more recent versions that we're going to use.

(If you are on Ubuntu 14.04 (Trusty Tahr) you only need to to `sudo apt-get install postgres-9.3` and you're done.)

* Add the APT repository

    ~~~ sh
    echo "deb http://apt.postgresql.org/pub/repos/apt/ wheezy-pgdg main" | sudo tee /etc/apt/sources.list.d/pgdg.list
    ~~~
    
1. Ensure that the common CA certificates are installed.

    ~~~ sh
    sudo apt-get install wget ca-certificates
    ~~~
    
2. Retrieve the APT repository's key and add it to your local keyring.

    ~~~ sh
    wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
    ~~~
    
3. Download an updated package list and upgrade outdated packages.
    
    ~~~ sh
    sudo apt-get update && sudo apt-get upgrade
    ~~~
    
4. Install PostgreSQL 9.3 and its corresponding development files.
    
    ~~~ sh
    sudo apt-get install postgresql-9.3 postgresql-server-dev-9.3
    ~~~
    
5. Create an initial PostgreSQL user and grant him the necessary rights to create databases.
    
    ~~~ sh
    sudo -u postgres createuser -d [username]
    ~~~

#### Setting up Ruby

We're going to use [rbenv](https://github.com/sstephenson/rbenv) to manage Ruby. It's an elegant solution, mostly self-explanatory and easy to use. If you're familiar with setting up Ruby or if you've already got it installed feel free to skip this section. Just make sure that you're on Ruby 2.1.2 (or higher).

Most of the following instructions are blatantly copied from rbenv README's [installation section](https://github.com/sstephenson/rbenv/blob/master/README.md#installation).

1. Check out rbenv into `~/.rbenv`.

    ~~~ sh
    $ git clone https://github.com/sstephenson/rbenv.git ~/.rbenv
    ~~~

2. Add `~/.rbenv/bin` to your `$PATH` for access to the `rbenv`
   command-line utility.

    ~~~ sh
    $ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile
    ~~~

    **Ubuntu Desktop note**: Modify your `~/.bashrc` instead of `~/.bash_profile`.

    **Zsh note**: Modify your `~/.zshrc` file instead of `~/.bash_profile`.

3. Add `rbenv init` to your shell to enable shims and autocompletion.

    ~~~ sh
    $ echo 'eval "$(rbenv init -)"' >> ~/.bash_profile
    ~~~

    _Same as in previous step, use `~/.bashrc` on Ubuntu, or `~/.zshrc` for Zsh._

4. Restart your shell so that PATH changes take effect. (Opening a new terminal tab will usually do it.) Now check if rbenv was set up:

    ~~~ sh
    $ type rbenv
    #=> "rbenv is a function"
    ~~~

5. Install [ruby-build](https://github.com/sstephenson/ruby-build), which provides the `rbenv install` command, allowing you to easily install new Ruby versions.

    ~~~ sh
    git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
    ~~~
    
6. Install several dependencies for building Ruby.

    ~~~ sh
    sudo apt-get install build-essential zlib1g-dev libssl-dev libreadline6-dev libyaml-dev git libpq-dev
    ~~~

7. Install Ruby 2.1.2.

    ~~~ sh
    rbenv install 2.1.2
    ~~~

### Bootstrapping *#pants*

1. Clone *#pants*.

    ~~~ sh
    git clone https://github.com/hmans/pants.git
    ~~~
    
2. Add `therubyracer` to the Gemfile as a dependency of [*execjs*](https://github.com/sstephenson/execjs).

    ~~~ sh
    cd pants
    echo "gem 'therubyracer',  platforms: :ruby" >> Gemfile
    ~~~

3. Install Gem dependencies.

    ~~~ sh
    bundle
    ~~~

4. Generate a cryptographically secure secret key.

    ~~~ sh
    rake secret
    ~~~

5. Change the production database's user to the one you've created earlier.

    ~~~ sh
    sed -i 's/username\:\ pants/username\:\ [username]/' config/database.yml
    ~~~
    
6. Bootstrap the database.

    ~~~ sh
    SECRET_KEY_BASE='[secret-key]' RAILS_ENV=production rake db:setup
    ~~~

7. Create a *#pants* user.

    ~~~ sh
    rails console
    > User.hosted.create! domain: '[domain-name]', password: '[password]', admin: true
    ~~~

8. Fire up *#pants* vor the very first time. You'd be able to access *#pants* at `http://[domain-name]:3000/`.

    ~~~ sh
    SECRET_KEY_BASE='[secret-key]' RAILS_ENV=production rails server -d
    ~~~

### ToDo

Some things are left as an exercise to the reader. Here's what you can do to help:

* Add instructions how to set up AWS S3.
* Add some tips on how to proxy *#pants*.