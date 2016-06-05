# Ruby setup with rbenv

There are several ways of installing ruby, two of the more popular are with the ruby managers: [rbenv](https://github.com/rbenv/rbenv) or [rvm](https://rvm.io). Both of them allow you to handle several versions of ruby in your machine in a graceful way. 

This guide will help you install ruby through rbenv, but if you a are a RVM kind of pal, feel free to install it your [way](https://rvm.io/rvm/install) 

## Installing rbenv

1. Check out rbenv into `~/.rbenv`.

    ~~~ sh
    $ git clone https://github.com/rbenv/rbenv.git ~/.rbenv
    ~~~
    
2. Add `~/.rbenv/bin` to your `$PATH` for access to the `rbenv`
   command-line utility.

    ~~~ sh
    $ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile
    ~~~

    **Ubuntu Desktop note**: Modify your `~/.bashrc` instead of `~/.bash_profile`.

    **Zsh note**: Modify your `~/.zshrc` file instead of `~/.bash_profile`.

3. Run `~/.rbenv/bin/rbenv init` for shell-specific instructions on how to
   initialize rbenv to enable shims and autocompletion.

4. Restart your shell so that PATH changes take effect. (Opening a new
   terminal tab will usually do it.) Now check if rbenv was set up:

    ~~~ sh
    $ type rbenv
    #=> "rbenv is a function"
    ~~~

## Installing Ruby 

1. Run the following in your terminal (this may take a while..) 

    ~~~ sh
    $ rbenv install 2.3.0 
    ~~~

    We are installing ruby 2.3.0, but any version greater or equal to ruby 2.2 should work

2. Make sure everything was successfully installed: 

    ~~~ sh
    $ ruby -v
    ruby 2.3.0p0 (2015-12-25 revision 53290) [x86_64-darwin15]
    ~~~

# Installing Rails

1. Run the following in your terminal (this could also take a while):

    ~~~ sh
    $ gem install rails
    ~~~

    And that's it! We just need to verify the installation 

    ~~~ sh
    $ rails --version
    $ Rails 4.2.5
    ~~~

    Rails version should be greater or equal to 4.2 