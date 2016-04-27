# UNDER CONSTRUCTION

Welcome to the linaro-on-zedboard wiki!

The current guide is heavily based on [the one that Digilent® provides](https://reference.digilentinc.com/_media/zedboard_gswel_guide.pdf), but with some minor alterations based on the current lab setup.

## The setup
The lab is based on [Zedboard™ with Zynq®-7000 All Programmable SoC](http://zedboard.org/product/zedboard) and specificaly on [this kit](http://zedboard.org/sites/default/files/product_briefs/PB-AES-Z7EV-7Z020_G-v12.pdf).

For the guide you will need at least these components:
* Zedboard™
* At least 4GB SD Card. (included in the kit)

For setting up a complete environment you will also need:
* Ethernet cable
* USB adapter: Male Micro-B to Female Standard-A (included in the kit)
* USB hub
* USB Keyboard
* USB mouse
* USB webcam

## Formatting the SD Card
### Step 1
Identify the SD card device node. Identify this node by making sure to remove the SD card
from your Linux machine and then running `lsblk`:

    ➜  ~ lsblk
    NAME   MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
    sda      8:0    0 465.8G  0 disk 
    ├─sda1   8:1    0   100M  0 part 
    ├─sda2   8:2    0  97.6G  0 part 
    ├─sda3   8:3    0   100G  0 part /
    └─sda4   8:4    0     2G  0 part [SWAP]
    sr0     11:0    1  1024M  0 rom  

After first running `lsblk`, insert the SD card and run the command again:

    ➜  ~ lsblk
    NAME   MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
    sda      8:0    0 465.8G  0 disk 
    ├─sda1   8:1    0   100M  0 part 
    ├─sda2   8:2    0  97.6G  0 part 
    ├─sda3   8:3    0   100G  0 part /
    └─sda4   8:4    0     2G  0 part [SWAP]
    sr0     11:0    1  1024M  0 rom
    sdd      8:48   1   7.5G  0 disk
    └─sdd1   8:49   1   3.7G  0 part /media/ZED_BOOT

A new line containing the SD card device node will appear the second time you run lsblk. In
the example above, the SD card device node is /dev/sdd, highlighted in red.

### Step 2

Some distributions will automatically mount any partitions on an SD Card when you insert it.
Input the `df` command to see if the SD card has any mounted partitions. If it does, ensure that
you unmount these automatically mounted partitions before you repartition the disk.

### Step 3

### Step 4


## The Linux File System

## Building the Linux Kernel
