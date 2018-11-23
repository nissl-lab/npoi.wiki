Since NPOI uses System.Drawing.Common, you must install libgdiplus and libc6 on Linux system.

##Ubuntu 16.04 and above

```
apt-get install libgdiplus libc6-dev

ln -s /usr/lib/libgdiplus.so /usr/lib/gdiplus.dll
```

[Here is a Scott's Post about using Sysem.Drawing.Common](https://www.hanselman.com/blog/HowDoYouUseSystemDrawingInNETCore.aspx)

[![Analytics](https://ga-beacon.appspot.com/UA-39118634-1/how_to_use_NPOI_on_Linux)](https://github.com/tonyqus/npoi)