# INTRODUCTION
At the moment only audio plug-ins are supported. You can use third party audio encoders with IFME. Although We are eager to ship various encoders along with it, some are restricted by licenses or simply won't work on all kinds of hardware. So we would like to encourage you to make your own. Keep in mind that it must support command line interface.

## FIRST STEP
Because of simplicity, IFME uses configuration files for plug-ins. You need your binaries and a configuration file `*.ini` under your plugin folder. Let's say all you need is `myplugin.exe` and `myplugin.dll`, then you should copy these two files inside `myplugin` folder.
It should look like this:
```
..\plugins\myplugin\_myplugin.ini
..\plugins\myplugin\myplugin.exe
..\plugins\myplugin\myplugin.dll
```
* If your plug-in requires files under sub-folders you should copy them as necessary.<br>
* INI file is needed by IFME to recognize and load your encoder.
* That extra underline "_" as name prefix is also needed, or it won't load. It is added to prevent conflict in case of your plugin also uses the same name for its settings file.

After all files are ready inside your folder, you should edit your configuration file.

### INI FILE EXPLAINED
There are different sections and tags. Sections are enclosed in  `[square brackets]`. Tags are defined by `=` Space before and after `=` is important. Below these are explained. Don't include quotation marks!

**[info]**<br>
**type** = `audio`<br>
*currently only value is audio. tells which type of plugin*

**support** = `mkv` or `mp4`<br>
*Required for container compatibility. Use mkv if your format is not supported by MP4 container.*

**[profile]**<br>
**arch =** `32` or `64`<br>
*Defines if it is 32-bit or 64-bit plugin. 64-bit plugins won't be loaded on 32-bit systems.*

**name =** `Plug-in Title`<br>
*This name will appear on audio codec list. Example: MY ENCODER X*

**dev =** `NAME OF DEVELOPER, COPYRIGHT HOLDER`<br>
*You should write developer's name here. This is not where you put your own name.*

**ver =** `number`<br>
*This is version number for binary used as plugin. Example: `2.0.3`*

**web =** `URL`<br>
*web address for developer's site. Again, developer's.*

**[provider]**<br>
**name =** `Your Name`<br>
*Your name/nick name*

**update =** `Direct URL of txt file containing version number`<br>
*This is required if you want to use auto update. plain text file should contain only version number. leave empty result disable update*

**download =** `Direct URL of IFX file`<br>
*if IFME detects change in update txt, it will download and install from here. leave empty result disable update*

**[app]**<br>
**bin =** `myplugin.exe`<br>
*name of your plugin's executable.*

**ext =** `ogg`<br>
*use desired extension for output file. example: `ogg` `mp3` `mp4`*

**quality =** `128,256,512,1024,2048,4096`<br>
*this is list of values available under audio encoder window. directly sent to executable after bitrate parameter. example: `128,320,512` or `-5,-5.5,-6.0`*

**default =** `128`<br>
*default value chosen from list above.*

**[arg]**<br>
**input =** `parameter`<br>
*Fixed. If your plugin requires parameter before input filename type it here.Can be empty. Ex: `-i`*

**output =** `parameter`<br>
*Fixed. If your plugin requires parameter before output filename type it here.Can be empty. Ex: `-of`*

**bitrate =** `parameter`<br>
*Fixed. work mode parameter for encoder. Note that quality value follows after this. Can be empty. Example: `-cbr -vbr -abr -lossless`*

**advance =** `parameter`<br>
*Visible and editable via "Extra command line" textbox on program window. Example: `--cpu-threads 4`*

### Example
For a command like this:

`myencoder -input "input file" --vbr -2.80 --damn-slow -output "output file".ogg`

you need something like this:

```
[info]
type = audio
support = mp4

[profile]
arch = 32
name = Awesome Audio Encoder
dev = Rolhen, Awesome Developer
ver = 2.22
web = http://www.ffmpeg.org/

[provider]
name = IFME
update = http://example.com/update/plugins/windows/32bit/aae.txt
download = http://example.com/project/ifme/plugins/windows/32bit/aae.ifx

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
```

## FINALLY
You need to define extension but IFME will take care of the *filename*. So don't type something like `0001.wav`

After you edit everything, you can save your file and IFME will load it next time you start. 
You need to make different ***.ini** files for different working modes like cbr vbr etc.. All should be in the same folder with your executable.<br>
so a naming scheme like this would be useful:<br>

* `_oggcoder-cbr.ini`
* `_oggcoder-vbr.ini`
* `_oggcoder-abr.ini`

Also use different name for each one under profile section or they would look alike under encoder list, which would be confusing.

Providers who wish to host plugins on their own server should provide HTTP direct link for IFME to fetch files.

You can leave empty if did not wish to host or provide update.

