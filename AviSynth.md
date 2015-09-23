#AviSynth
Starting from version 4.9.5, IFME support to render AviSynth Scripts. Version 5 and above support AviSynth natively!

## What is AviSynth?
AviSynth is a powerful tool for video post-production. It provides ways of editing and processing videos. AviSynth works as a frameserver, providing instant editing without the need for temporary files.

AviSynth itself does not provide a graphical user interface (GUI), but instead relies on a script system that allows advanced non-linear editing. While this may at first seem tedious and unintuitive, it is remarkably powerful and is a very good way to manage projects in a precise, consistent, and reproducible manner. Because text-based scripts are human readable, projects are inherently self-documenting. The scripting language is simple yet powerful, and complex filters can be created from basic operations to develop a sophisticated palette of useful and unique effects.

## Install
There are have two type of AviSynth, Single Thread (ST) and Multi Thread (MT), most AviSynth plugins using MT.

* Download latest [AviSynth 2.6+](http://avisynth.nl/index.php/Main_Page#Official_builds) and then install.
* Download latest [AviSynth 2.6+ MT](http://forum.doom9.org/showthread.php?t=148782)
* Extract and replace `avisynth.dll` at `system32`

### Verify Installation
With IFME 5, you can check your AviSynth installation :+1:
![](http://i.imgur.com/ZCx49ah.png)

## Scripting
Editing AviSynth script can be pain without preview, code completion and error finder, just like Visual Studio IDE, there software do just that!

[Download](https://github.com/AvsPmod/AvsPmod/releases/latest) and Install AvsPmod, this allow you to edit script very easy, error checking plus can be view video while editing :+1:

Take note that when do scripting, please don't apply **MeGUI** place holder like `<input>`. AvsPmod and IFME wont recognized these code.

### Source Filters
AviSynth relaying source filter that able to play video files, by default AviSynth ship `DirectShowSource`, sometime this didn't give best result, you might change source filters like [`FFVideoSource`](http://avisynth.nl/index.php/FFmpegSource) or [`DSS2`](http://forum.doom9.org/showpost.php?p=1699301&postcount=33)

Take a look at [this](http://avisynth.nl/index.php/External_filters#Source_Filters) you will find a lot that can use :trollface:

### Example
Downscale 720p to 480p with YUV444
```
animu=DirectShowSource("d:\animu.mp4")
ConvertToYV24(animu)
Spline64Resize(animu, 852, 480, src_left=0, src_top=0, src_width=0, src_height=0)
```
Can be express just one line:
```
DirectShowSource("d:\animu.mp4").ConvertToYV24().Spline64Resize(852, 480)
```
Edit with AvsPmod
![](http://i.imgur.com/VZpGxe7.png)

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
#### Take note:
`X:\img\` Location of images is stored, **must write full path!**

`%06d` A placeholder of number increment. if you have 0 ~ 999, write `%d`. If you have 0000 ~ 9999 write `%04d`

#### Preview
Try open it with MPC-HC, if you see video display correctly.

To flip add `FlipVertical()` and/or `FlipHorizontal()`, for example:

```
ImageSource("F:\img\img_sequence_%06d.tiff", 0, 124, 25).FlipVertical()
```
