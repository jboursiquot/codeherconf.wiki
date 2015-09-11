You should have Ruby, Rails, Bundler and Git installed after this setup. You are expected to have some familiarity with the command line.

### Individually
* Ruby: Download version 1.9.3 or above from https://www.ruby-lang.org/en/downloads/
* Bundler: A dependency manager for Ruby. After installing Ruby, on the command line, enter `gem install bundler`
* Rails-API: A trimmed down version of Rails, designed for building APIs. On the command line, enter `gem install rails-api`
* Git: Download the latest for your Operating Systems from http://git-scm.com/downloads

### Using Ruby Version Manager (Mac OS X users)
* Install Ruby Version Manager (http://rvm.io/rvm/install)
* Run `rvm install 2.1.1`
* Run `gem install bundler`
* Run `gem install rails-api`

### Using Rails Installer
You can use Rails Installer to get all of those components installed as part of one package or you can install them individually.

* Head over to http://railsinstaller.org and download the appropriate package for your Operating System.

### Test Your Setup

On the command line:

* `ruby -v` should return `ruby 1.9.3` or above
* `rails-api -v` should return `Rails 3.2` or above
* `git --version` should return `git version 1.8` or above
* `bundle -v` should return `Bundler`