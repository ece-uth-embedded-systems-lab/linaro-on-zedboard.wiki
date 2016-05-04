# UNDER CONSTRUCTION

Welcome to the linaro-on-zedboard wiki!

The current guide is heavily based on [the one that Digilent® provides](https://reference.digilentinc.com/_media/zedboard_gswel_guide.pdf), but with some minor alterations. Some of them are:
* The use of a newer Linaro release
* Linux kernel compilation with drivers for USB webcams
* etc **todo**

The structure of the guide is the following, and you should follow it with the order shown:

0. [Home](https://github.com/ece-uth-embedded-systems-lab/linaro-on-zedboard/wiki)
1. [Formatting the SD card](https://github.com/ece-uth-embedded-systems-lab/linaro-on-zedboard/wiki/Formatting-the-SD-Card)
2. [The Linux File System](https://github.com/ece-uth-embedded-systems-lab/linaro-on-zedboard/wiki/The-Linux-File-System)
3. [Building the Linux Kernel](https://github.com/ece-uth-embedded-systems-lab/linaro-on-zedboard/wiki/Building-the-Linux-Kernel)
4. [Obtaining the BOOT.BIN File](https://github.com/ece-uth-embedded-systems-lab/linaro-on-zedboard/wiki/Obtaining-the-BOOT.BIN-File)

## The Lab setup
The lab is based on [Zedboard™ with Zynq®-7000 All Programmable SoC](http://zedboard.org/product/zedboard) and specificaly on [this kit](http://zedboard.org/sites/default/files/product_briefs/PB-AES-Z7EV-7Z020_G-v12.pdf).

For the guide you will need at least these components:
* A machine with a Linux distribution installed (OpenSUSE, Ubuntu etc)
* Zedboard™
* At least 4GB SD Card (included in the kit)

For setting up a complete environment you will also need:
* Ethernet cable
* USB adapter: Male Micro-B to Female Standard-A (included in the kit)
* USB hub
* USB Keyboard
* USB mouse
* USB webcam