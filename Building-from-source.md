# Compile from source code
This allow you get up to date version of IFME, I will commit every bug fix :+1:

IFME can be build and compile under Microsoft Windows and Linux, for Linux I will be using Ubuntu/Linux Mint *(Debian based linux)*

## In this chapter
* [Build under Windows](https://github.com/Anime4000/IFME/wiki/Building-from-source#windows)
* [Build under Linux](https://github.com/Anime4000/IFME/wiki/Building-from-source#linux)

## Windows
### Getting Ready
You need install these to compile IFME from source code:

* [Install](https://go.microsoft.com/fwlink/?LinkId=532606&clcid=0x409) Microsoft Visual Studio 2015
* [Install](http://www.jrsoftware.org/isdl.php) Inno Setup 5 (Unicode)
* [Install](http://nebm.ist.utl.pt/~glopes/wget/) wget.exe to `\Windows\System32`
* [Install](http://www.7-zip.org/download.html) 7-zip *(if you using 64bit windows, please use 64bit 7-zip)*

#### Microsoft Visual Studio 2015
This allow you to compile IFME

#### Inno Setup 5 (Unicode)
This allow you to install IFME. 

#### wget.exe
This allow you download all required component and library to make IFME working

#### 7-zip
This allow `configure.cmd` and `Makefile.cmd` working. If you using Windows 64bit please install 64bit version of 7-zip...

### Let's build
* First clone IFME by clicking [**Download Zip**](https://github.com/Anime4000/IFME/archive/master.zip)
* Extract downloaded zip file
* Run `configure.cmd`, this take a while since checking and download required files :trollface:
* Run `Makefile.cmd`, to start building

This will produce a installer `ifme-version-x86x64_windows.exe`, run it and begin install! If you plan to portable mode, simply checked **Portable Mode**

### Finish
Installer `ifme-version-x86x64_windows.exe` will install with appropriate bit-ness of your Machine, for example, 32bit Windows, installer will install 32bit stuff, same with 64bit Windows.

Easy right :)

## Linux
### Getting Ready
You need install these to make building IFME working perfectly!

* [Mono 4.0+](http://www.mono-project.com/download/#download-lin) *C# 6.0 compatible*
* MediaInfo `sudo apt-get install mediainfo`
* 7-zip `sudo apt-get install p7zip-full`
* A working `wget` command (`sudo apt-get install wget`)
* A working `git` command (`sudo apt-get install git`)

#### Mono 4.0+
Ubuntu provide older builds of Mono, and IFME cannot compile since I has been using C# 6.0

#### MediaInfo
This allow IFME to capture video information such as `resolution`

#### 7-zip
This allow `configure` script to extract files

#### wget
Download IFME required files and component

#### git
Allow you download IFME and other source code

### Let's build
* Go to your favorite folder, in this example: `cd ~/Desktop/`
* `git clone https://github.com/Anime4000/IFME.git ifme5`
* `cd ifme5/`
* `./configure`
* `make`

This will produce `ifme5-x64_linux.tar.xz` extract it what ever you like.

### Finish
`ifme5-x64_linux.tar.xz` will produce:
* `ifme` *launch file*
* `ifme-bin` *main program, do not execute this!*
* `ifme-xterm` *open IFME with xterm Terminal Emulator*
* `ifme-gnome` *open IFME with gnome Terminal Emulator*

