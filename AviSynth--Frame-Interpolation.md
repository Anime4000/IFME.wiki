# Convert 23.976fps to 60fps or 120fps
Make your video more smoother and more real, plus helps reduce eye strains, most Smart TV has this feature, for example **Sony MotionFlow XR 240**.

## Install
To convert, you need [AviSynth+ installed](https://github.com/Anime4000/IFME/wiki/AviSynth#download) on your computer.

### Get these file before proceed
* [AviSynth+](https://www.dropbox.com/sh/oxx5cm9hkbpj5oz/AAC_nKqyuFCSriPPNRm9oRzva/AviSynth%2B%20r2294.7z?dl=0)
* [AvsPmod](https://github.com/AvsPmod/AvsPmod/releases) *script editor*
* [SVPFlow](https://sourceforge.net/projects/ifme/files/avisynth%2B/avisynth%2B_svpflow.7z/download) *AviSynth+ Frame Interpolation plugins*

### Install & Extract
* Install **AviSynth+**
* Extract **AvsPmod** any where *make AvsPmod.exe shortcut if need*
* Extract **SVPFlow** `plugins` & `plugins64` into `C:\Program Files (x86)\AviSynth+`

### Check SVPFlow install
![Screenshot](http://i.imgur.com/8z3hUK3.png)

## Let's Start!
* Open `AvsPmod.exe`
* Paste and Edit this script
```
Video="robot_imouto.mp4"
Core=4
NewNum=120
NewDen=1
Preset="Medium"
Tuning="Film"
UseGPU=true

DirectShowSource(Video).ConvertToYV12()
InterFrame(Cores=Core, Preset=Preset, Tuning=Tuning, NewNum=NewNum, NewDen=NewDen, GPU=UseGPU)
```
### Script Explanation
* `Video=` (string) Path of video file *only file name will assume video & script in same folder*
* `Core=` (int) How many CPU core need to use
* `NewNum=` (int) How many fps
* `NewDen=` (int) Divide how many fps, eg: 59.94fps = 60000 / 1001
* `Preset=` (string) `"Medium"`, `"Fast"`, `"Faster"`, `"Fastest"`
* `Tuning=` (string) `"Film"`, `"Smooth"`, `"Fast"`, `"Weak"`
* `UseGPU=` Use nVidia/AMD GPU for acceleration

### Encode!
Save your script
![AvsPmod](http://i.imgur.com/qsgaUWx.png)

Import to IFME
![IFME](http://i.imgur.com/r0Ln87c.png)

Encode
![x265](http://i.imgur.com/ES0bzpt.png)

ENJOY!!!