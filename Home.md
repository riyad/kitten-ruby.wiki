This project aims to deliver a GUI client for the Git version control system.

Currently the Ruby version is the supported most advanced version.

## Features ##

* Cloning
* History browsing
* Staging/unstaging
* Committing

Please have a look at the [[ToDo]]s for features, that are planed/missing.

## Requirements ##

* Ruby (currently 1.8, until there are Qt4 and KDE4 bindings for 1.9)
* Qt4 and KDE4 Ruby bindings
* Git (at least 1.6)
* RubyGems
  * mime-types Gem
  * diff-lcs Gem

### Install needed packages ###

When using Debian or (K)Ubuntu you can install the necessary packages with
    sudo aptitude install ruby ruby-kde4 rubygems
    sudo gem install mime-types diff-lcs

## Instructions ##

* Clone the repository
* Get the submodules
* Generate the UI and resource classes
* Run

You can do this with the following instructions

    git clone git://gitorious.org/kitten/ruby.git ~/your/local/clone
    cd ~/your/local/clone
    git submodule init
    git submodule update
    make
    patch -p1 < rbuic_fixes.patch
    ruby main.rb
