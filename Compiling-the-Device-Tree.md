The device tree is a data structure that describes the hardware present in your system to the Linux
kernel. The tree lists devices as “nodes” that contain information needed for the corresponding driver
to operate properly. The kernel parses through these nodes and initializes a driver for each of them
during the boot up process.

The Linux repository contains a default device tree for the ZedBoard that corresponds with the Linux Hardware Design. You may find this default device tree at `linux/arch/arm/boot/dts/zynq-zed-adv7511.dts`.

Users must update the device tree to reflect any changes made to the Linux hardware design in Xilinx Platform Studio. Common changes that require an update to the device tree include, but are not limited to, changing the physical address of an IP core, changing the priority of an interrupt used by a device driver, and adding or removing an IP core.

In addition to describing the hardware, the device tree is also home to the boot arguments that configure the kernel at boot time. Boot arguments can be specified that instruct the kernel to do many different things. What should most concern you, is that this is also where the kernel is told what file system to load. This means that you will need to modify the zynq-zed-adv7511.dts file to indicate which file system you are using.

If you are using a Linaro file system to boot the ZedBoard, open zynq-zed-adv7511.dts in a text editor and replace the line containing the bootargs definition with the following code:

    make zynq-zed-adv7511-xcomm.dtb
    cp arch/arm/boot/zynq-zed-adv7511-xcomm.dtb /media/BOOT/devicetree.dtb


    