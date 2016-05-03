Digilent maintains a Linux source tree targeted to run on Digilent system boards. This repository contains custom drivers for onboard peripherals and attachable Pmods. Before building the kernel users must first download and install the ARM GNU tools from Xilinx. The installer and instructions for these Xilinx tools are available at: http://wiki.xilinx.com/zynq-tools.

Based on the guide [here](https://wiki.analog.com/resources/tools-software/linux-drivers/platforms/zynq).

### Step 1
The downloads are available [here](http://www.xilinx.com/support/download.html). For this guide we downloaded  *Vivado HLx 2016.1: WebPACK and Editions - Linux Self Extracting Web Installer* and installed WebPACK edition.

**Note:** You must have a Xilinx account.


### Step 2
Clone the linux kernel in your machine from its github repository:

    git clone https://github.com/analogdevicesinc/linux.git

    cd linux

    git checkout xcomm_zynq


### Step 3

    export ARCH=arm
    export CROSS_COMPILE=/path/to/your/arm/cross-compiler
    # e.g. export CROSS_COMPILE=/opt/CodeSourcery/Sourcery_G++_Lite/bin/arm-xilinx-linux-gnueabi-
    make zynq_xcomm_adv7511_defconfig

The command, `make ARCH=arm zynq_xcomm_adv7511_defconfig`, will configure the kernel to work properly with the hardware on your board. To view or alter this default configuration run the following command.


    make ARCH=arm menuconfig

The make `ARCH=arm menuconfig` command will open up a graphical interface for modifying the kernel. You must install the library *ncurses* on your system to successfully use menuconfig. Many operators commonly use this interface for selecting drivers built into the kernel and those built as loadable modules. Do not modify any of these settings right now.

#### Webcam support

After you execute make `ARCH=arm menuconfig`, follow the below path:

- Device Drivers <kbd>Enter</kbd>
    - [*] Multimedia support <kbd>y</kbd>
        - [y] Media USB Adapters <kbd>y</kbd>
            - <*> USB Video Class (UVC) <kbd>y</kbd>
                - [*] UVC input events device support


### Step 4
Run the following command to build the kernel:

    make ARCH=arm

If the build completes without errors, you will find the built kernel image (a single binary file named “zImage”) at linux/arch/arm/boot/zImage. Copy this file to the FAT partition of the SD Card.