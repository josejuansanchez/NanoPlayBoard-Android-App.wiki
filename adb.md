### Grab Android screenshot to computer via ADB
```
adb shell screencap -p | perl -pe 's/\x0D\x0A/\x0A/g' > screen.png
```
[Reference](http://blog.shvetsov.com/2013/02/grab-android-screenshot-to-computer-via.html).