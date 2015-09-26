* **INTRODUCTION**<br>
At the moment only audio plug-ins are supported. You can use third party audio encoders with IFME. Although We are eager to ship various encoders along with it, some are restricted by licenses or simply won't work on all kinds of hardware. So we would like to encourage you to make your own. Keep in mind that it must support command line interface.

* **FIRST STEP**<br>
Because of simplicity, IFME uses configuration files for plug-ins. You need your binaries and a configuration file(*.ini) under your plugin folder. Let's say all you need is "myplugin.exe" and "myplugin.dll", then you should copy these two files inside "myplugin" folder.
It should look like this:<br><br>
..\plugins\myplugin\_myplugin.ini<br>
..\plugins\myplugin\myplugin.exe<br>
..\plugins\myplugin\myplugin.dll<br><br>
>* If your plug-in requires files under sub-folders you should copy them as necessary.<br>
>* INI file is needed by IFME to recognize and load your encoder. That extra underline "_" as name prefix is also needed, or it won't load. It is added to prevent conflict in case of your plugin also uses the same name for its settings file.<br>
After all files are ready inside your folder, you should edit your configuration file.

* **INI FILE EXPLAINED**<br>
There are different sections and tags. Sections are enclosed in  [square brackets]. Tags are defined by "=" Space before and after "=" is important. Below these are explained. Don't include quotation marks!

**[info]**<br>
**type = audio**<br>
currently only value is audio. tells which type of plugin<br>
**support = "mkv" or "mp4"**<br>
Required for container compatibility. Use mkv if your format is not supported by MP4 container.

**[profile]**<br>
**arch = "32" or "64"**<br>
Defines if it is 32-bit or 64-bit plugin. 64-bit plugins won't be loaded on 32-bit systems.<br>
**name = "Plug-in Title"**<br>
This name will appear on audio codec list. Example: MY ENCODER X<br>
**dev = "NAME OF DEVELOPER, COPYRIGHT HOLDER"**<br>
You should write developer's name here. This is not where you put your own name.<br>
**ver = "number"**<br>
This is version number for binary used as plugin. Example: 2.0.3<br>
**web = "URL"**<br>
web address for developer's site. Again, developer's.

**[provider]**<br>
**name = "Your Name"**<br>
**update = "Direct URL of txt file containing version number"**<br>
This is required if you want to use auto update. plain text file should contain only version number.<br>
**download = "Direct URL of IFZ file"**<br>
if IFME detects change in update txt, it will download and install from here.

**[app]**<br>
**bin = "myplugin.exe"**<br>
name of your plugin's executable.<br>
**ext = "output file extension"**<br>
use desired extension for output file.<br>
**quality = "list of values separated by commas"**<br>
this is list of values available under audio encoder window. directly sent to executable after bitrate parameter. example: 128,320,512 or -5,-5.5,-6.0<br>
**default = "one of the values from quality"**<br>
default value chosen from list above.

**[arg]**<br>
**input = "parameter"**<br>
Fixed. If your plugin requires parameter before input filename type it here.Can be empty. Ex: -i<br>
**output = "parameter"**<br>
Fixed. If your plugin requires parameter before output filename type it here.Can be empty. Ex: -of<br>
**bitrate = "parameter"**<br>
Fixed. work mode parameter for encoder. Note that quality value follows after this. Can be empty. Example: -cbr -vbr -abr -lossless<br>
**advance = "parameter"**<br>
Visible and editable via "Extra command line" textbox on program window. Example: --cpu-threads 4

for a command like this<br>
**myencoder -input "input file" --vbr -2.80 --damn-slow -output "output file".ogg**<br>
you need something like this:


[app]<br>
bin = myencoder<br>
ext = ogg<br>
quality = -1.0,-2.80,-3.2,-5<br>
default = -2.80


[arg]<br>
input = -input<br>
output = -output<br>
bitrate = --vbr<br>
advance = --damn-slow

* **FINALLY**<br>
You need to define extension but IFME will take care of the filename. So don't type something like "0001.wav"<br><br>
After you edit everything, you can save your file and IFME will load it next time you start. 
You need to make different *.ini files for different working modes like cbr vbr etc.. All should be in the same folder with your executable.<br>
so a naming scheme like this would be useful:<br>
_oggcoder-cbr.ini<br>
_oggcoder-vbr.ini<br>
_oggcoder-abr.ini<br><br>
Also use different name for each one under profile section or they would look alike under encoder list, which would be confusing.<br><br>
Providers who wish to host plugins on their own server should provide direct link for IFME to fetch files.