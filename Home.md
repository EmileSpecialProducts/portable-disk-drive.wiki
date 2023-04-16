Welcome to the portable-disk-drive wiki!
***
This version of the portable-disk-drive uses a Wifi manager to setup the Wifi setting.
This has the advantage that you do not need to change code to make this work for you.
Just connect using you phone to the ESP hotspot and setup the Wifi settings.
You can reset the Wifi Settings by holding in the Boot Button for 5 Seconds.
And press the reset after this as it sometimes will go in to boot mode.
## Brows: 
You can brows your SD card.  Using your web Add browser just enter your IP address  and you will get this screen: 
![](https://github.com/EmileSpecialProducts/portable-disk-drive/blob/master/Doc/Images/Browser.png?raw=true)
## OTA update:
I have added the OTA software update, as this is a lot more fun than using the USB interface to program the device.  In the Ardino GUI you will need to Export Complied Binary and use one to the following commands, it is possible that you need to edit the files. 
OTA8266.cmd
,OTAESP32.cmd
,OTAESP32C3.cmd
,OTAESP32S2.cmd

## FAQ:
Q1) ESP power supply problem when you power the ESP from an USB adapter.

A1) The ESP when using Wifi can use up to 500mA and then the SD card will also add something to this, so some times the USB will not supply sufficient current.
***
Q2) Why is the is the down / Upload so slow.

A2)  This is mainly because the Wifi handling is not so fast on the ESP compared to your PC.
***
Q3) What is the Maximum sd-card size.

A3) At the moment this is 32GB.

