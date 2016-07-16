Welcome to the ruby-installfest-windows wiki!

# Ruby and the Dev Kit

## Download Ruby

Visit [RubyInstaller.org](http://rubyinstaller.org/) and click the _Download_ button (or go straight to the [download page](http://rubyinstaller.org/downloads/)).

I recommend _not_ installing 64-bit Ruby on Windows for now. There are still dependency issues that are pretty rough to deal with, so just choose an appropriate version of Ruby. As of this writing, [Ruby 2.3.0](http://dl.bintray.com/oneclick/rubyinstaller/rubyinstaller-2.3.0.exe) is the latest package for Windows.

## Download the Development Kit

On the same page, download the appropriate version of the Development Kit—for Ruby 2.0 and above, 32-bit. As of this writing, [this is the DevKit to download](http://dl.bintray.com/oneclick/rubyinstaller/DevKit-mingw64-32-4.7.2-20130224-1151-sfx.exe).

## Install Ruby

Find the Ruby installer in your _Downloads_ folder, and run it.

**Be sure to check _Add Ruby executables to your PATH_ on the screen after after accepting the license agreement.**

## Extract the Development Kit

Once you've installed Ruby, run the DevKit executable. It will prompt you to choose a download location. **Pay attention to where it's extracted.** For simplicity's sake, you might want to extract it to a subfolder of your Ruby installation directory (_e.g._ `C:\Ruby230\devkit`).

## Install the Development Kit

Open a command prompt (regular `cmd` is fine) and navigate to the folder where you extracted the DevKit.

```shell
cd \Ruby230\devkit
```

_Init_, and then _install_ the DevKit.

```shell
ruby dk.rb init
ruby dk.rb install
```

If you get a message that `ruby` is not a recognized command, then either you forgot to add the Ruby executables to your PATH during installation, or you haven't restarted your command prompt since then.

To add the executables to your PATH if they're not already there, run this from the Windows command prompt (`cmd`):

```shell
set PATH=%PATH%;C:\Ruby230\bin
```

(If you installed a version other than 2.3.0, substitute the correct folder name.)

# Node

If you don't already have Node installed on your machine, [download it now](https://nodejs.org/en/) (the "Current" version is fine). When installing it, be sure "Add to PATH" is included on the _Custom Setup_ screen.

# Git

If you don't already have Git, [download it](https://git-scm.com/download/win) and install it.

When given the choices for _Adjusting your PATH environment_, choose **Run Git and included Unix tools from the Windows Command Prompt**. You can still use Git Bash instead of `cmd` if you choose this option, but Git will _also_ work from `cmd`.

When given the choices for _Configuring the line ending conversions_, choose one of the first two options. both of which **commit Unix-style line endings**. My personal vote is the second choice: **Checkout as-is, commit Unix-style line endings**.

# Bundler, SQLite, and Rails

## Install Bundler

Open a command prompt, and run the following command to install [Bundler](http://bundler.io/):

```shell
gem install bundler
```

Rubygems is Ruby's package management system. Bundler, meanwhile, tracks the specifics versions of each dependency needed by your projects, via a file named `Gemfile`. Think of it as the equivalent of the _dependecies)_ section of `package.json` in a JavaScript app.

## Install SQLite

Run the following to install SQLite, a very simple relational database system:

```shell
gem install sqlite3
```

You can safely ignore the "ASCII-8BIT to UTF-8" warnings.

## Install Rails

Now type the following:

```shell
gem install rails
```

You may get more "ASCII-8BIT to UTF-8" warnings. You can ignore them.
