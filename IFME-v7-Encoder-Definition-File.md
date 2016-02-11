Video
```ini
[config]
guid = deadbeef-0265-0265-0265-026502650265
type = video
mp4 = True

[properties]
name = x265 HEVC Encoder (GCC 5.2)
ver = 1.8+31-b6156a08b1de
cpu = 64
dev = MultiCoreWare
web = http://x265.org/

[update]
version =
download =

[video]
ext = hevc
bitdepth = 8,10,12
preset = ultrafast,superfast,veryfast,faster,fast,medium,slow,slower,veryslow,placebo
tune = psnr,ssim,grain,zerolatency,fastdecode
mode = 3

[video.app]
8 = x265-08.exe
10 = x265-10.exe
12 = x265-12.exe

[video.arg]
y4m = -y4m
input = -
output = -o
preset = -p
tune = -t
framecount = -f

[video.mod.0]
name = Single pass, Quality-based
arg = --crf
type = float
dp = 1
step = 0.1
min = 0
max = 51
default = 28
multipass = False

[video.mod.1]
name = Single pass, Target bitrate (kbps)
arg = --bitrate
type = int
dp = 0
step = 1024
min = 0
max = 10485760
default = 1024
multipass = False

[video.mod.2]
name = Multi pass, Target bitrate (kbps)
arg = --bitrate
type = int
dp = 0
step = 1024
min = 0
max = 10485760
default = 1024
multipass = True
firstpass = --pass 1
lastpass = --pass 2
nthpass = --pass 3
```

Audio
```ini
[config]
guid = deadbeef-eaac-eaac-eaac-eaaceaaceaac
type = audio
mp4 = True

[properties]
name = Nero ACC Encoder
ver = 1.5.4.0
cpu = 32
dev = Nero AG, 2009
web = http://www.nero.com/enu/company/about-nero/nero-aac-codec.php

[update]
version =
download =

[audio]
ext = mp4
mode = 3
frequency = 0,8000,12000,16000,22050,24000,32000,44100,48000,96000,192000
channel = 0,1,2

[audio.app]
bin = faac

[audio.arg]
input = -if -
output = -of
advance = -ignorelength

[audio.mod.0]
name = Variable Bit Rate
arg = -br
quality = 24000,32000,45000,64000,80000,96000,112000,128000,160000,192000,224000,256000,320000,400000,500000,512000,640000
default = 128000

[audio.mod.1]
name = Constant Bit Rate
arg = -cbr
quality = 24000,32000,45000,64000,80000,96000,112000,128000,160000,192000,224000,256000,320000,400000,500000,512000,640000
default = 128000

[audio.mod.2]
name = Quality
arg = -q
quality = 1.0,0.9,0.8,0.7,0.6,0.5,0.4,0.3,0.2,0.1
default = 0.5
```