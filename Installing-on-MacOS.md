[homebrew]:https://brew.sh/
[nvm]:https://github.com/creationix/nvm/

If you have a Mac that doesn't yet have a **command line development environment** installed, here's what I do! These instructions have been most recently tested on February 23, 2019 on a 2014 Mac Mini running macOS 10.14.3 Mojave.

Open a **Terminal** window and do the following:

1. **Install XCode Command Line Tools** - `xcode-select --install`
2. **Install node installer installer** - Go to [homebrew][homebrew] and copy/paste the entire script string that begins with `/usr/bin/ruby -e`...then `brew doctor` to check that everything is okor`
3. **Install node installer** - We use [nvm][nvm], which officially doesn't support `brew`, but we will use it anyway because it's easy: `brew install nvm` and ***follow the instructions*** to set everything up.
4. Install node** - Use nvm to install it!

## APPENDIX: DETAILS

#### nvm installation details

After using `brew install nvm` you have to do the following for **each user** if it's not just your account on the laptop.

* create nvm working directory: `mkdir ~/.nvm`
* add nvm configuration to your `~/.bash_profile`: (see below)

These are the instructions to add to `~/.bash_profile` from my installation using `brew install nvm`. The following instructions will create the file if necessary then append text from the terminal input. Magical!
```
touch ~/.bash_profile
cat >> ~/.bash_profile
```
After typing the above `cat` line, copy/paste the following into the waiting terminal...
```
export NVM_DIR="$HOME/.nvm"
[-s "/usr/local/opt/nvm/nvm.sh" ] && . "/usr/local/opt/nvm/nvm.sh" # This loads nvm
[-s "/usr/local/opt/nvm/etc/bash_completion" ] && . "/usr/local/opt/nvm/etc/bash_completion" # this loads bash completion
```
...and then press **CTRL-D** on your keyboard to finish using terminal input. This will then write everything in the buffer to the file, which you can confirm happened by typing:
```
ls 
more ~/.bash_profile
```
