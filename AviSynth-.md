In this guide, you will able to install and use AviSynth+

## Download
Download and Install these

* [AviSynth+](https://github.com/AviSynth/AviSynthPlus/releases)
* [AvsPmod](https://github.com/AvsPmod/AvsPmod/releases) *AviSynth script editor*

## Test
After done installing, test if AviSynth+ working properly with IFME

Create a blank file with `.avs` file extension and then save.
```
Video="kawaii_animu.mp4"
DirectShowSource(Video).ConvertToYV12()
```
*take note `Video=` variable, if no absolute path, AviSynth+ assume video and script file are in same folder*

Then you can Import newly created `*.avs` file into IFME

Good Luck!