**Update:** From now on IFME uses **stdin** for audio encoders instead of **WAV temp file.** This required some modifications to **INI** files. Here are some for QAAC and NeroAAC tested with v5.1.6 on win7x64:<br>
32-bit QAAC<br>
https://onedrive.live.com/redir?resid=6C7F09DE3FC7148C%2113323&authkey=%21AIc2oA0kLa45BxA&ithint=file%2C7z<br>
64-bit QAAC<br>
https://onedrive.live.com/redir?resid=6C7F09DE3FC7148C%2113324&authkey=%21AMrTOmg6EnstyQI&ithint=file%2C7z<br>
Nero AAC<br>
https://onedrive.live.com/redir?resid=6C7F09DE3FC7148C%2113326&authkey=%21ALSmP6lk7qyZDy4&ithint=file%2C7z<br><br>
***
Nice, there are people asking about different codecs. AAC is good, and there are many free tools to enjoy it. So why not use them with IFME?<br><br>


By default you have FAAC encoder. You may or may not like it. In case you want to try something else, there are options like Nero and Apple encoders. Unfortunately SOME won't work on Linux. So you need windows version.<br><br>


to use Apple's encoder outside Apple's software, you need a tool called QAAC.<br>
https://sites.google.com/site/qaacpage/home 
<br>
download "qaac-x.xx.zip" (x=version)<br>
There are two folders x86 and x64. Choose what you want. copy them inside qaac(or qaac64) folder under plugins.<br>
Also copy these INI files in the same folder:<br>
32bit https://onedrive.live.com/redir?resid=6C7F09DE3FC7148C!13316&authkey=!AEBWb0hJhCIUIJc&ithint=file%2c7z <br>
64bit https://onedrive.live.com/redir?resid=6C7F09DE3FC7148C!13317&authkey=!ADGscrfau5o0y3U&ithint=file%2c7z 
<br>
these files tested with IFME v5.1.0 64 bit on win7.<br><br>

64bit QAAC only works if you have latest 64 bit iTunes. 32bit QAAC can work if you have mere Apple Application Support installed, you dont even need whole QuickTime player. There are instructions on the internet if you want to use minimal installation.<br> That's all for QAAC and Apple.<br><br>

Nero's encoder can be downloaded here:<br>
http://www.nero.com/enu/company/about-nero/nero-aac-codec.php 
<br>
They ask for an email address. Some people kept asking where is file. Nero says no email=no file.<br>
if you downloaded it successfully, that's good. Now you need neroAacEnc.exe inside NeroAAC folder under plugins. Meanwhile don't forget to download INI files here: <br>
https://onedrive.live.com/redir?resid=6C7F09DE3FC7148C!13318&authkey=!ABKNZU1-ne4Ba04&ithint=file%2c7z 
<br>
Nero only have 32 bit encoder but it works on either system.<br>

If you have other AAC encoders or customized INI files for these two, feel free to share your own. Please respect licenses. The more the merrier.<br>
-SailorOnDaTea