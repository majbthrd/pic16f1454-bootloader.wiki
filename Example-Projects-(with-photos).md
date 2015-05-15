Whether you like them or hate them, here are some personal projects where I used the pic16f1454-bootloader and example code available via this project site.  How could you use the PIC16F1454 in your projects?

# foot-activated keyboard

![foot-activated keyboard](https://raw.githubusercontent.com/majbthrd/pic16f1454-bootloader/master/wiki/images/projects/mfootkey.jpg)

I got fed up with needing to trigger something on my PC whilst sitting at the lab bench with scope probes in both hands.  My solution was to adapt the "passfob" example to work with a commercial foot switch.

# isolated USB serial to USB serial cable

![isolated USB serial to USB serial cable](https://raw.githubusercontent.com/majbthrd/pic16f1454-bootloader/master/wiki/images/projects/mdualpic.jpg)

This device has two PIC16F1454; each has the "minimalCDC" example loaded.  They are interconnected with a Si8421 digital isolator.  Both sides of the link see a USB CDC serial port, and each is electrically isolated from the other.

# bare-bones PIC16F1454 breakout board

![bare-bones PIC16F1454 breakout](https://raw.githubusercontent.com/majbthrd/pic16f1454-bootloader/master/wiki/images/projects/mmblink0.jpg)

This PCB plugs into a solderless breadboard and connects to a USB extension cable.  I used it to develop the 
["blink0"](https://github.com/majbthrd/blink0) and ["somepixel"](https://github.com/majbthrd/somepixel) projects.

# Dapper Miser

![Dapper Miser](https://raw.githubusercontent.com/majbthrd/pic16f1454-bootloader/master/wiki/images/projects/mmdapper2015.jpg)

I believe this to be the least expensive to manufacture ARM development board with integrated debugger in the world.  A PIC16F1454 works as a CMSIS-DAP debug interface for an ARM Cortex-M0 processor.

# ANSI C12.18 Type 2 Optical Port adapter

![](https://raw.githubusercontent.com/majbthrd/pic16f1454-bootloader/master/wiki/images/projects/moptolink2.jpg)

This [open-source hardware and software project](http://sourceforge.net/projects/typetwo/) leverages a PIC16F1459 to provide an optical serial port interface for power meters.

# nRF24L01 adapter

![](https://raw.githubusercontent.com/majbthrd/pic16f1454-bootloader/master/wiki/images/projects/mpicnrf.jpg)

A PIC16F1454 to nRF24L01 adapter

# ESP8266 programmer

Why struggle with some generic USB to serial adapter when you could modify the "minimalCDC" example and use a PIC16F454 to not only provide the serial adapter, but provide the handshaking needed to reboot an ESP8266 into its firmware update mode?

All Wiki content and images are (C) Copyright Peter Lawrence All Rights Reserved Redistribution without permission is not authorized