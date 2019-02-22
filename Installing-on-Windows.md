The game system hasn't been developed for Windows systems, but I've tried a couple approaches. There are issues noted below, but you can at least run the client and server without Arduino connection.

## Option 1: Windows Subsystem for Linux

Windows 10 officially supports installing Ubuntu! Here's [installation instructions](https://docs.microsoft.com/en-us/windows/wsl/install-win10).

After you have it installed:
```
// first time installation
cd YOUR_DEV_DIRECTORY_HERE
git clone https://github.com/daveseah/bp2019-pong.git
cd bp2019-pong
cd game
npm ci

// run the game client
npm run client &
npm run server
// ctrl-c to stop server, then type 'fg' and ctrl-c to stop the client
```

Serial port enumeration and script execution pathnames are different in Windows than in Unix-style systems (MacOS, Linux), so the `npm list:ports` command does not work. I have also not tested serial port communication with the arduino devices, but imagine that this will require rework of our code.

## Option 2: Install Scoop for Powershell

[Scoop](https://scoop.sh/) is similar to Homebrew on the Mac: it is a system for installing popular command line packages without messing up your entire operating system. It installs its packages into your user folder in the `scoop` directory and updates your command paths.

I followed the instructions [here](https://spin.atomicobject.com/2018/06/18/windows-node-js/) to install NodeJS on Windows using Scoop, and this is what I did after opening **PowerShell**, the command line terminal built-into current versions of Windows (replacing CMD.EXE) and [installing Scoop](https://spin.atomicobject.com/2017/12/20/windows-command-line-installer/):
```
scoop install nodejs nvm
scoop install sudo
sudo npm install --global --production windows-build-tools
scoop install git openssh
```
If your windows username **has a space** in it (e.g. Dave Seah), you also have to edit a `settings.txt` file in `%HOMEPATH%\scoop\apps\nvm\current` so the `root:` entry uses **short filename** (this is a workaround for windows version of nvm) . To find the short filename, open PowerShell and type:
```
cd c:\users
cmd /c dir /x
```
You will see a list of user directories and the short name (e.g. DAVESE~1). Substitute that into the `root` entry. For example:
* old: `root: C:\Users\Dave Seah\scoop\persist\nvm\nodejs`
* new: `root: C:\Users\DAVESE~1\scoop\persist\nvm\nodejs`

Now you can finally **install** the repo. Again in PowerShell you'll do this one time:
```
nvm install 10.9
nvm use 10.9

cd YOUR_DEV_DIRECTORY_HERE
git clone https://github.com/daveseah/bp2019-pong.git
cd bp2019-pong
cd game
npm ci
```
Then do the regular running thing in PowerShell. You'll need **two PowerShell** windows:

* in window one: `npm run server`
* in window two: `npm run client`

Then browse to `localhost:3000` and you should see the game. Editing the source files in the `game` directory will also cause the game to automatically recompile if you are tweaking things. 

**serial ports haven't been tested** either though; the `npm run list:ports` command fails on Windows currently.


