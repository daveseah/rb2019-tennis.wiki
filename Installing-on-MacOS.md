[homebrew]:https://brew.sh/
[nvm]:https://github.com/creationix/nvm/

If you have a Mac that doesn't yet have a **command line development environment** installed, here's what I do! These instructions have been most recently tested on February 23, 2019 on a 2014 Mac Mini running macOS 10.14.3 Mojave.

```
TL;DR    We will use Homebrew to install nvm. 
         Then, we will use nvm to install node/npm.
```
We'll be installing several tools:

* Apple's **XCode Command Line Tools** are extra programs not usually included on a Macintosh because they're of interest only to software developers. They are a prerequisite to run other tools we'll be installing. 
* The XCode Command Line Tools include **Git**, the source control software that is essential to our code sharing workflow.
* For other command line tools not provided by Apple, we will use the **HomeBrew** package manager, which simplifies installation considerably.
* Our system uses **NodeJS**, which is a hugely popular runtime environment for system programming using Javascript. It includes the **Node Package Manager** (npm) which is used to install and manage the thousands of NodeJS packages (including YOURS) available. 
* Sometimes you need to ensure that your program works with a *SPECIFIC* version of NodeJS/Node Package Manager. We use **Node Version Manager** (nvm) to select the specific version for our project via a special `.nvmrc` file that is included in the repo.

```
*** IMPORTANT NOTE ***

npm and nvm are DIFFERENT COMMANDS
npm = node "package" manager
nvm = "which node version to use" manager

In general:
  You'll use 'npm' very frequently for common programming tasks
  You'll use 'nvm' for changing which version of NodeJS to use
```

## Installing the Basics

Open a **Terminal** window and do the following:

1. **Install XCode Command Line Tools** - `xcode-select --install`
2. **Install Homebrew** - Go to [homebrew][homebrew] and copy/paste the entire script string that begins with `/usr/bin/ruby -e`...then `brew doctor` to check that everything is ok
3. **Install NVM** - We use [nvm][nvm], so install by typing `brew install nvm` 

NOTE: Installing `nvm` via HomeBrew requires you to add some stuff to your user `~/` directory: see [Appendix A](#appendix-a-nvm-installation-details) below!

## Prepping Development Folder

I like to keep my CLI-based projects in a folder at `~/dev`. Make sure you open a NEW terminal window to ensure `nvm` is completely installed from the last step, and close the old ones.

**Create your `dev` directory** if you don't already have one.
```
  cd ~
  mkdir dev
  cd dev
```
We'll now **install node with nvm**, first picking a **version** using the command `nvm ls-remote --lts` to list the "long term support" versions of Node. I picked the latest version, `v10.15.1 (Latest LTS: Dubnium)` from the list because WHY NOT.
```
nvm install v10.15.1
(produces this output)
Downloading and installing node v10.15.1...
[...]
Now using node v10.15.1 (npm v6.4.1)
Creating default alias: default -> v10.15.1
```
Node is installed! Confirm by typing:
```
  node --version
```
You should see a string like `v10.15.1` appear! HOORAY YOU ARE DONE!

---

## Appendix A: NVM Installation Details

After using `brew install nvm` you have to do the following for **each user** if it's not just your account on the laptop. 

Do the following in your user folder from the Terminal:

* change to user folder: `cd ~`
* create nvm working directory: `mkdir .nvm`
* add nvm configuration to your `.bash_profile`: (see below)

To add nvm configuration, you have to add some scripts to your `.bash_profile`. 
```
touch ~/.bash_profile
cat >> ~/.bash_profile
```
After typing the above `cat` line, copy/paste the following lines into the waiting terminal...
```
## NVM SETUP
export NVM_DIR="$HOME/.nvm"
[ -s "/usr/local/opt/nvm/nvm.sh" ] && . "/usr/local/opt/nvm/nvm.sh"  # This loads nvm
[ -s "/usr/local/opt/nvm/etc/bash_completion" ] && . "/usr/local/opt/nvm/etc/bash_completion"  # This loads nvm bash_completion
## END NVM SETUP
```
...and then press **CTRL-D** on your keyboard to finish using terminal input. This will then write everything in the buffer to the file, which you can confirm happened by typing:
```
ls -a ~
cat ~/.bash_profile
```
You **must close and reopen terminal** for nvm to work. So do that now, then open a **NEW** terminal window and confirm nvm is working:
```
nvm --version
```
That should produce a number like `0.34.0`, which is the version of nvm that was installed.

If there is an **error** and you are sure there is no typo on your part, the script lines you pasted into `.bash_profile` may have changed from that is listed here; check the output of the `brew install nvm` command to see if they have changed.

## Appendix B: Multiple Users

I set up a deployment account that does not have admin access. Had to do the following:
* as admin, `chmod -R /usr/local/opt/nvm a+rx` to give read/execute permission to all users
* as deployment account, follow the instructions in **Appendix A**


