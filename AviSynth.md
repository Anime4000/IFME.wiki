#AviSynth
Starting from version 4.9.5, IFME support to render AviSynth Scripts.

## What is AviSynth?
Here very simple explanation.

AviSynth is a Front-End video script which contain De-interlaced, Crop, High Frame Rate and etc.., you can preview `*.avs` script by opening via MPC-HC.

There are have two type of AviSynth, Single Thread (ST) and Multi Thread (MT), most AviSynth plugins using MT.

## Install
* Download latest [AviSynth 2.6+](http://avisynth.nl/index.php/Main_Page#Official_builds) and then install.
* Download latest [AviSynth 2.6+ MT](http://forum.doom9.org/showthread.php?t=148782)
* Extract and replace `avisynth.dll` at `SysWOW64` or `system32`
* Download latest [K-Lite Codec Pack Mega](http://codecguide.com/download_k-lite_codec_pack_mega.htm)
* Install [K-Lite Codec Pack Mega](http://codecguide.com/download_k-lite_codec_pack_mega.htm), make sure select advance setup and select **Option 9: Lots of Stuff**

With these step, you can open `*.avs` script via MPC-HC, is good method to preview before start encoding.

## Scripting
### Image Sequence
You can convert images into video via AviSynth. *Require IFME 4.9.6+*

#### Supported Format
(e)bmp, dds, jpg/jpe/jpeg, pal, pcx, png, pbm/pgm/ppm, raw, sgi/bw/rgb/rgba, tga, tif/tiff.

#### Step
*for example purpose, image file name:* `img_sequence_000000.tiff` until `img_sequence_000124.tiff`

1. First create a empty file, simply open [Notepad++](http://notepad-plus-plus.org/download/) for best editing.
2. Identify your images, make sure it's properly number and know last image.
3. Write and Save *myscript.avs*:
```
ImageSource("X:\img\img_sequence_%06d.tiff", 0, 124, 25)
             ↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑   ↑  ↑↑↑  ↑↑
             Location                        |  |||  ||>fps
                                             |  |||
                                             |  |||>last frame
                                             |
                                             |>first frame
                                           
```

Try open it with MPC-HC, if you see video display wrongly,

you can add this properties `FlipVertical()` and/or `FlipHorizontal()`, for example:

```
ImageSource("F:\img\img_sequence_%06d.tiff", 0, 124, 25).FlipVertical()
```

#### Take note:
`X:\img\` Location of images is stored, **must write full path!**

`%06d` A placeholder of number increment. if you have 0 ~ 999, write `%d`. If you have 0000 ~ 9999 write `%04d`