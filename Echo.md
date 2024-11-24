# Amazon Echo Hardware Root via eMMC Debug Pins

The pages that follow describe the methods through which our small group of independent researchers have successfully rooted the Amazon Echo, allowing it to run a custom Linux kernel and to run custom code.

<br>

The basic summary of the steps is:

1. Format an SD card with this image: [debian-sd.tgz](https://mega.nz/#!dpASzSTD!9uYMQeIt7UOey1ni40FrhMuOihfT5YBySGU8Bgpm6IQ) ([mirror](http://f.vanderpot.com/echo/debian-sd.tgz))

2. Connect an SD card adapter to the Amazon Echo debug pins as outlined in this diagram:

![Echo Debug Pinout](https://github.com/echohacking/wiki/blob/master/resources/pinout.png?raw=true)

> [!NOTE]
> Note that you will need to supply external power to the card reader as the +3v on the Echo is not active

3. Insert the previously formatted SD card into the adapter

4. Using a UART-USB reader connect to the serial terminal using the pinout in the diagram above in step 2
You can use a program like putty or other various software to read from the USB reader. The [Armorview PL2303](https://www.amazon.com/Armorview-PL2303HX-RS232-Module-Converter/dp/B008AGDTA4) device should work well and can be found on the Amazon store.The ttl should be set to 1.8v.

5. Power on the Echo using the power cable supplied by Amazon.

6. You should see a U-Boot log, followed by a login prompt. The username:password is:
```
root:echo
```

## Resources

* The [Whitepaper](https://vanderpot.com/Clinton_Cook_Paper.pdf) Ike Clinton and Lance Cook Co-Authored
* [Echo Internal Filesystem](https://mega.nz/#!gk5FFKxT!NJTh20N3xkS8P_cRos05CWvE9KgACHc-lrUZJKiZKN8) ([mirror](http://f.vanderpot.com/echo/emmc.img))
* [Bootable SD Card Image](https://mega.nz/#!dpASzSTD!9uYMQeIt7UOey1ni40FrhMuOihfT5YBySGU8Bgpm6IQ) ([mirror](http://f.vanderpot.com/echo/debian-sd.tgz))
* [The echoroot project](https://andrerh.gitlab.io/echoroot/)

