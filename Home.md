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
    sda      8:0    0 111,8G  0 disk 
    ├─sda1   8:1    0   450M  0 part 
    ├─sda2   8:2    0   100M  0 part /boot/efi
    ├─sda3   8:3    0    16M  0 part 
    └─sda4   8:4    0 111,2G  0 part 
    sdb      8:16   0 465,8G  0 disk 
    ├─sdb1   8:17   0   510M  0 part 
    ├─sdb2   8:18   0  46,6G  0 part /
    ├─sdb3   8:19   0 382,8G  0 part /mnt/529AEDF09AEDD091
    ├─sdb4   8:20   0  28,3G  0 part 
    └─sdb5   8:21   0   7,6G  0 part [SWAP]
 

After first running `lsblk`, insert the SD card and run the command again:

    ➜  ~ lsblk
    NAME   MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
    sda      8:0    0 111,8G  0 disk 
    ├─sda1   8:1    0   450M  0 part 
    ├─sda2   8:2    0   100M  0 part /boot/efi
    ├─sda3   8:3    0    16M  0 part 
    └─sda4   8:4    0 111,2G  0 part 
    sdb      8:16   0 465,8G  0 disk 
    ├─sdb1   8:17   0   510M  0 part 
    ├─sdb2   8:18   0  46,6G  0 part /
    ├─sdb3   8:19   0 382,8G  0 part /mnt/529AEDF09AEDD091
    ├─sdb4   8:20   0  28,3G  0 part 
    └─sdb5   8:21   0   7,6G  0 part [SWAP]
    sdc      8:32   1   3,7G  0 disk 
    └─sdc1   8:33   1   3,7G  0 part /media/3472-745B


A new line containing the SD card device node will appear the second time you run lsblk. In
the example above, the SD card device node is /dev/sdc, highlighted in red.

### Step 2

Some distributions will automatically mount any partitions on an SD Card when you insert it.
Input the `df` command to see if the SD card has any mounted partitions. If it does, ensure that
you unmount these automatically mounted partitions before you repartition the disk.

    ➜  ~ df
    Filesystem     1K-blocks      Used Available Use% Mounted on
    udev             3998988         0   3998988   0% /dev
    tmpfs             803248      9704    793544   2% /run
    /dev/sdb2       47930248  38811436   6661008  86% /
    tmpfs            4016220     38920   3977300   1% /dev/shm
    tmpfs               5120         4      5116   1% /run/lock
    tmpfs            4016220         0   4016220   0% /sys/fs/cgroup
    /dev/sda2          98304     37987     60317  39% /boot/efi
    /dev/sdb3      401344508 227058924 174285584  57% /mnt/529AEDF09AEDD091
    tmpfs             803248        48    803200   1% /run/user/1000
    /dev/sdc1        3878912     21632   3857280   1% /media/3472-745B

Call `umount` for each of the mounted partitions on your SD Card to remove them.

    ➜  ~ sudo umount /media/3472-745B
    ➜  ~ df
    Filesystem     1K-blocks      Used Available Use% Mounted on
    udev             3998988         0   3998988   0% /dev
    tmpfs             803248      9700    793548   2% /run
    /dev/sdb2       47930248  38811696   6660748  86% /
    tmpfs            4016220     38948   3977272   1% /dev/shm
    tmpfs               5120         4      5116   1% /run/lock
    tmpfs            4016220         0   4016220   0% /sys/fs/cgroup
    /dev/sda2          98304     37987     60317  39% /boot/efi
    /dev/sdb3      401344508 227058924 174285584  57% /mnt/529AEDF09AEDD091
    tmpfs             803248        52    803196   1% /run/user/1000

### Step 3
Once you unmounted all of the partitions, you can begin to repartition the SD card with the `fdisk` tool. Open the SD card device using `fdisk` and issue command `p` to print the current SD card partition table.

    ➜  ~ sudo fdisk /dev/sdc
    
    Welcome to fdisk (util-linux 2.26.2).
    Changes will remain in memory only, until you decide to write them.
    Be careful before using the write command.
    
    
    Command (m for help): p
    Disk /dev/sdc: 3,7 GiB, 3980394496 bytes, 7774208 sectors
    Units: sectors of 1 * 512 = 512 bytes
    Sector size (logical/physical): 512 bytes / 512 bytes
    I/O size (minimum/optimal): 512 bytes / 512 bytes
    Disklabel type: dos
    Disk identifier: 0x012ef25d
    
    Device     Boot Start     End Sectors  Size Id Type
    /dev/sdc1        8192 7774207 7766016  3,7G  b W95 FAT32

Input the `d` command to delete any existing partitions. If only one partition exists, it will be selected automatically.

    Command (m for help): d
    Selected partition 1
    Partition 1 has been deleted.
    
    Command (m for help): p
    Disk /dev/sdc: 3,7 GiB, 3980394496 bytes, 7774208 sectors
    Units: sectors of 1 * 512 = 512 bytes
    Sector size (logical/physical): 512 bytes / 512 bytes
    I/O size (minimum/optimal): 512 bytes / 512 bytes
    Disklabel type: dos
    Disk identifier: 0x012ef25d

Once you have deleted the existing partitions, you can create the new partitions with the `n` command. Create two primary partitions with these properties.
 * Partition Number 1: A primary partition starting from the first cylinder with a size of 1GB.
 * Partition Number 2: A primary partition starting from the next available cylinder that ideally takes up the remainder of the available space on the SD Card.

Use the commands in the following terminal display to create these two partitions.

*Note:* The system will set any prompt you leave blank to the default value.

    Command (m for help): n
    Partition type
       p   primary (0 primary, 0 extended, 4 free)
       e   extended (container for logical partitions)
    Select (default p): p
    Partition number (1-4, default 1): 1
    First sector (2048-7774207, default 2048): 2048
    Last sector, +sectors or +size{K,M,G,T,P} (2048-7774207, default 7774207): +1G
    
    Created a new partition 1 of type 'Linux' and of size 1 GiB.
    
    Command (m for help): p
    Disk /dev/sdc: 3,7 GiB, 3980394496 bytes, 7774208 sectors
    Units: sectors of 1 * 512 = 512 bytes
    Sector size (logical/physical): 512 bytes / 512 bytes
    I/O size (minimum/optimal): 512 bytes / 512 bytes
    Disklabel type: dos
    Disk identifier: 0x012ef25d
    
    Device     Boot Start     End Sectors Size Id Type
    /dev/sdc1        2048 2099199 2097152   1G 83 Linux
    
    Command (m for help): n
    Partition type
       p   primary (1 primary, 0 extended, 3 free)
       e   extended (container for logical partitions)
    Select (default p): p
    Partition number (2-4, default 2): 2
    First sector (2099200-7774207, default 2099200): 
    Last sector, +sectors or +size{K,M,G,T,P} (2099200-7774207, default 7774207): 
    
    Created a new partition 2 of type 'Linux' and of size 2,7 GiB.
    
    Command (m for help): p
    Disk /dev/sdc: 3,7 GiB, 3980394496 bytes, 7774208 sectors
    Units: sectors of 1 * 512 = 512 bytes
    Sector size (logical/physical): 512 bytes / 512 bytes
    I/O size (minimum/optimal): 512 bytes / 512 bytes
    Disklabel type: dos
    Disk identifier: 0x012ef25d
    
    Device     Boot   Start     End Sectors  Size Id Type
    /dev/sdc1          2048 2099199 2097152    1G 83 Linux
    /dev/sdc2       2099200 7774207 5675008  2,7G 83 Linux

Once you make the required changes, use command `w` to write them  to the SD card's partition table. Issuing command `w` will cause `fdisk` to automatically exit.

    Command (m for help): w
    The partition table has been altered.
    Calling ioctl() to re-read partition table.
    Syncing disks.

### Step 4
The final step to partitioning your SD card is creating the file systems. Format Partition Number 1 to FAT with the label "ZED_BOOT" and Partition Number 2 to EXT4 with label "ROOT_FS". Use the utility `mkfs` to format your partitions.
    
    ➜  ~ sudo mkfs -t vfat -n ZED_BOOT /dev/sdc1 
    mkfs.fat 3.0.28 (2015-05-16)
    ➜  ~ sudo mkfs -t ext4 -L ROOT_FS /dev/sdc2
    mke2fs 1.42.12 (29-Aug-2014)
    Creating filesystem with 709376 4k blocks and 177408 inodes
    Filesystem UUID: 2b18b281-e285-4eb2-8533-fc6975981ae6
    Superblock backups stored on blocks: 
    	32768, 98304, 163840, 229376, 294912
    
    Allocating group tables: done                            
    Writing inode tables: done                            
    Creating journal (16384 blocks): done
    Writing superblocks and filesystem accounting information: done

Ths SD card should be ready for the Linux file system once you have correctly formatted the partitions.


## The Linux File System

## Building the Linux Kernel
