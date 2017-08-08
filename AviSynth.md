In this guide, you will able to install and use AviSynth+

## Download
Download and Install these

* [AviSynth+](https://www.dropbox.com/sh/oxx5cm9hkbpj5oz/AAC_nKqyuFCSriPPNRm9oRzva/AviSynth%2B%20r2294.7z?dl=0)
* [AvsPmod](https://github.com/AvsPmod/AvsPmod/releases) *Script editor*

## Install
* Install **AviSynth+** with default options
* Open **AvsPmod** file and extract anywhere you like. To run, open `AvsPmod.exe`

## Test
After done installing, test if AviSynth+ working properly with IFME

Open AvsPmod, paste this code and save!
```
Video="kawaii_animu.mp4"
DirectShowSource(Video).ConvertToYV12()
```
*If no absolute path for `Video=`, AviSynth+ assume video & script are in same folder*

After you save `*.avs` file, Import into IFME, it should look like this:
![Screenshot](http://i.imgur.com/5q7Cpuk.png)

Good Luck!