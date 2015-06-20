# Installation Instructions: OS X

## 1. Install Homebrew

Homebrew is a package manager for OS X.  Package managers are programs that allow you to install other programs easily and keep them up to date.  While OS X doesn't have an official package manager, Homebrew is the industry standard and a good way to install all kinds of programs and development tools.  You can find the project [here](http://brew.sh), but the important instruction is this:

```shell
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

Copy that line and run it in your terminal to install Homebrew.

## 2. Install RVM and Ruby

RVM is a version manager for Ruby.  It is common to need multiple versions of Ruby on a single machine, and a program like RVM makes this easy to do.  You can install it by running the following lines in your terminal, one after the other.

```shell
https://get.rvm.io | bash -s stable
rvm install ruby 2.1.1
rvm use --default ruby 2.1.1
```

Once these have finished, you'll not only have RVM installed, but also Ruby version 2.1.1.

## 3. Download and Install the Project

`cd` into the directory that you want to download the program to and then run the following command

```shell
git clone https://github.com/Andrew-Max/try_rails_presentation.git
cd try_rails_presentation 
```

Now that we're inside the project, we can install the dependencies.  You can do that by running the following commands, one after another.

```shell
gem install bundler
bundle
rake db:migrate
rails s
```

You should get a bunch of output to the screen after running `rails s` and it _won't_ return you to the command prompt.  This means that the Rails server is running and you're ready to get started!