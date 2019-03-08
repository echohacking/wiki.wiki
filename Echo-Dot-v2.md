The second generation Echo Dot runs an Android based operating system. The Echo Dot is not recognized as an ADB device during normal operation. However, if the uber button (dot button on the top of the device) is held down while the device is booting the LED ring will turn green and the device can be recognized in fastboot mode.
```
x:platform-tools x$ ./fastboot devices
*removed*    fastboot
```
Unfortunately, running `fastboot oem unlock` failed on this device.
```
x:platform-tools x$ ./fastboot oem unlock
...
FAILED (remote: the command you input is restricted on locked hw)
finished. total time: 0.002s
```

## Resources
* [Teardown: Amazon Echo Dot 2 - EEVBlog Forum](http://www.eevblog.com/forum/reviews/teardown-amazon-echo-dot-2/)
* [Amazon-Echo-Dot-System-Image](https://blog.padil.la/2017/01/20/amazon-echo-dot-system-image/)
* [Direct link to firmware update 564196920](http://amzdigitaldownloads.edgesuite.net/obfuscated-otav3-9/1b9718ec2da663bb299676df977055c9/update-kindle-full_biscuit-272.5.6.4_user_564196920.bin)
* [Exploring the Amazon Echo Dot, Part 1](https://medium.com/@micaksica/exploring-the-amazon-echo-dot-part-1-intercepting-firmware-updates-c7e0f9408b59#.4blej5op2)
* [Exploring the Amazon Echo Dot, Part 2](https://medium.com/@micaksica/exploring-the-amazon-echo-dot-part-2-into-mediatek-utility-hell-b452f62e5e87#.yexcrv850)
* [Topic on XDA about the Echo Dot 2nd generation](https://forum.xda-developers.com/android/help/amazon-echo-dot-locked-hardware-t3512349)
* [eMMC pinout, how to read the firmware from the device and dissecting the various api's used on Echo Dot 2nd generation](https://brimorlabs.app.box.com/v/AlexaCloudDataReferenceGuide)