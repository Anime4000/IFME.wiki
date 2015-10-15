There aren't many FLAC encoders that use GPU acceleration. FLACCL (formerly FlaCuda) is one I know about. Due to incompatibility between versions and hardware, our developer decided not to include it by default.<br>

Latest flaccl from cuetools (2.1.5) won't work on older graphic cards.
Therefore some users need to use older version flaccl(0.3)instead.

Old version called FlaCuda is designed for nVidia CUDA instead of OpenCL so with ATI it probably won't work at all.(anyone tried?). FLACCL v0.3 and below designed for OpenCL and works like FlaCuda. Older GPU with lower CUDA version is compatible with this. New FLACCL versions are incompatible with some CUDA GPUs, mostly won't work with older CUDA version GPU.

Beside, FlaCuda and older FLACCL (v0.3) both won't recognize parameters like "--lax" and "--ignore-chunk-sizes", they will simply give error.
However they supports non-standard 9,10,11 compression levels without "--lax". You need "--lax" to use these levels with newer FLACCL or it obeys to FLAC standards.<br><br>

Also both encoders need a value after "--cpu-threads"  (ex: --cpu-threads 2,--cpu-threads 4,--cpu-threads 6...) , otherwise they won't automatically detect CPU count and will give error when "--cpu-threads" used (All versions support this parameter.)<br><br>

You can download binaries from cuetools page:<br>
http://www.cuetools.net/wiki/FLACCL#Download 

NEWER VERSION<br>
you will need these files inside your "flaccl" folder: <br> 
CUETools.Codecs.dll<br>
CUETools.Codecs.FLACCL.dll<br>
CUETools.Codecs.FLAKE.dll<br>
CUETools.FLACCL.cmd.exe<br>
flac.cl<br>
OpenCLNet.dll<br>
FLACCL ini https://onedrive.live.com/redir?resid=6C7F09DE3FC7148C!13320&authkey=!ALU71jpkyzzQLpA&ithint=file%2cini<br><br>


OLDER VERION (FlaCuda or FLACCL v0.3)<br>
I prefer to use "flacuda" as folder name and rename either exe to "flacuda.exe", this way INI file works with either one.<br>
CUETools.Codecs.dll<br>
CUETools.Codecs.FLACCL.dll<br>
CUETools.Codecs.FLAKE.dll<br>
flac.cl<br>
flacuda.exe<br>
OpenCLNet.dll<br><br>

OpenCL related files my not be available for FlaCuda(since it is only designed for CUDA)<br>
FlaCuda ini https://onedrive.live.com/redir?resid=6C7F09DE3FC7148C!13319&authkey=!AESEE9auRn6x8Sc&ithint=file%2cini

<br><br>
If you have more alternatives, feel free to share.<br>
-SailorOnDaTea