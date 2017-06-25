# Convert 23.976fps to 60fps or 120fps
Make your video more smoother and more real, plus helps reduce eye strains, most Smart TV has this feature, for example **Sony MotionFlow XR 240**.

## Install
To convert, you need [AviSynth+ installed](https://github.com/Anime4000/IFME/wiki/AviSynth#download) on your computer.

### Get these file before proceed
* [AviSynth+](https://github.com/AviSynth/AviSynthPlus/releases)
* [AvsPmod](https://github.com/AvsPmod/AvsPmod/releases) *script editor*
* [SVPFlow](https://sourceforge.net/projects/ifme/files/avisynth%2B/avisynth%2B_svpflow.7z/download) *AviSynth+ Frame Interpolation plugins*

### Install & Extract
* Install **AviSynth+**
* Extract **AvsPmod** any where *make AvsPmod.exe shortcut if need*
* Extract **SVPFlow** `plugin` & `plugin64` into `C:\Program Files (x86)\AviSynth+`

### Check SVPFlow install
![Screenshot](http://i.imgur.com/8z3hUK3.png)

## Let's Start!
* Open `AvsPmod.exe`
* Paste and Edit this script
```
Video="robot_imouto.mp4"
Cores=4

DirectShowSource(Video).ConvertToYV12()

InterFrame(Cores=Cores, Preset="Medium", Tuning="Film", NewNum=120, NewDen=1, GPU=true)
```