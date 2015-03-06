# Mac Development Setup

There are a few tools you will need to get the most out of your development platform. The first is Xcode. Obviously you should download Xcode, even if you never plan on using it (which you should). Secondly you should familiarize yourself with the Unix command line (by default OS X uses the BASH shell environment, though you can use another if you want). I recommend using iTerm2 instead of the default Terminal for its built in TMUX support - but that's beyond the scope of this article.

Now that you have Xcode downloaded you should open it up. You should be prompted to install some extra command-line tools. You will need these to get the most out of your Mac, so download them if you haven't already blindly dismissed the popup window. In case you aren't prompted you can download the tools manually via the terminal with the following command `xcode-select --install`.

Remember - if you ever aren't sure what a command does or how to use it, you can usually look it up with the command `man <command name here>`. Not every command will have a man page, instead they'll most likely have a help menu that you display which `<command name here> --help`.

### Installing Homebrew
One of the most useful features of Linux is its inclusion of a package manager. Unfortunately OS X doesn't have one by default so you'll need to install one yourself. The two most actively maintained are MacPorts and Homebrew. We'll be using Homebrew. Don't install MacPorts as they two do NOT play nicely together. Thanks to the power of THE INTERNET, getting this program is a one-liner: `ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`.

### Download NodeJS
Thanks to Homebrew, to get started with NodeJS all we need do is run `brew install nodejs` and Homebrew will automagically install all the necessary dependencies before installing NodeJS itself. Along with NodeJS, Homebrew will also install Node's package manager `npm`. We'll learn more about how to use `npm` later. Until then, take the time to familiarize yourself with your updated environment.