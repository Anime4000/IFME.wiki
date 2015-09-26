* **INTRODUCTION**

At the moment only audio plug-ins are supported. You can use third party audio encoders with IFME. Although We are eager to ship various encoders along with it, some are restricted by licenses or simply won't work on all kinds of hardware. So we would like to encourage you to make your own. Keep in mind that it must support command line interface.

* **FIRST STEP**

Because of simplicity, IFME uses configuration files for plug-ins. You need your binaries and a configuration file(*.ini) under your plugin folder. Let's say all you need is "myplugin.exe" and "myplugin.dll", then you should copy these two files inside "myplugin" folder.
It should look like this:

..\plugins\myplugin\_myplugin.ini

..\plugins\myplugin\myplugin.exe

..\plugins\myplugin\myplugin.dll

* If your plug-in requires files under sub-folders you should copy them as necessary.
* INI file is needed by IFME to recognize and load your encoder. That extra underline "_" as name prefix is also needed, or it won't load. It is added to prevent conflict in case of your plugin also uses the same name for its settings file.

After all files are ready inside your folder, you should edit your configuration file.

* **INI FILE EXPLAINED**

There are different sections and tags. Sections are enclosed in  [square brackets]. Tags are defined by "=" Space before and after "=" is important. Below these are explained. Don't include quotation marks!

**[info]**

**type = audio**

currently only value is audio. tells which type of plugin

**support = "mkv" or "mp4"**

Required for container compatibility. Use mkv if your format is not supported by MP4 container.


**[profile]**

**arch = "32" or "64"**

Defines if it is 32-bit or 64-bit plugin. 64-bit plugins won't be loaded on 32-bit systems.

**name = "Plug-in Title"**

This name will appear on audio codec list. Example: MY ENCODER X

**dev = "NAME OF DEVELOPER, COPYRIGHT HOLDER"**

You should write developer's name here. This is not where you put your own name.

**ver = "number"**

This is version number of your plugin. Example: 2.0.3

**web = "URL"**

web address for developer's site. Again, developer's.


**[provider]**

**name = "Your Name"**

**update = "Direct URL of txt file containing version number"**

This is required if you want to use auto update. plain text file should contain only version number 

**download = "Direct URL of IFZ file"**

if IFME detects change in update txt, it will download and install from here.


**[app]**

**bin = "myplugin.exe"**

name of your plugin's executable.

**ext = "output file extension"**

use desired extension for output file.

**quality = "list of values separated by commas"**

this is list of values available under audio encoder window. directly sent to executable after bitrate parameter. example: 128,320,512 or -5,-5.5,-6.0

**default = "one of the values from quality"**

default value chosen from list above.


**[arg]**

**input = "parameter"**

Fixed. If your plugin requires parameter before input filename type it here.Can be empty. Ex: -i

**output = "parameter"**

Fixed. If your plugin requires parameter before output filename type it here.Can be empty. Ex: -of

**bitrate = "parameter"**

Fixed. work mode parameter for encoder. Note that quality value follows after this. Can be empty. Example: -cbr -vbr -abr -lossless

**advance = "parameter"**

Visible and editable via "Extra command line" textbox on program window. Example: --cpu-threads 4


for a command like this

myencoder -input "input file" --vbr -2.80 --damn-slow -output "output file".ogg

you need something like this:


[app]

bin = myencoder

ext = ogg

quality = -1.0,-2.80,-3.2,-5

default = -2.80



[arg]

input = -input

output = -output

bitrate = --vbr

advance = --damn-slow

* **FINALLY**

You need to define extension but IFME will take care of the filename. So don't type something like "0001.wav"


After you edit everything, you can save your file and IFME will load it next time you start. 
You need to make different *.ini files for different working modes like cbr vbr etc.. All should be in the same folder with your executable.

so a naming scheme like this would be useful:

_oggcoder-cbr.ini

_oggcoder-vbr.ini

_oggcoder-abr.ini


Also use different name for each one under profile section or they would look alike under encoder list, which would be confusing.

Providers who wish to host plugins on their own server should provide direct link for IFME to fetch files.