# Using a Linaro File System

The first step in preparing the Linaro file system is to obtain the tarball of your preferred Linaro Ubuntu distribution. You can obtain these from Linaro at http://releases.linaro.org/ by clicking the desired version and then traversing to ubuntu/precise-images. Linaro provides several different Ubuntu builds, some of which are very lightweight and do not use a desktop. You can download the latest version that does contain a graphical desktop and that has been tested on the ZedBoard with:

        ➜  ~ wget http://releases.linaro.org/archive/12.11/ubuntu/precise-images/ubuntu-desktop/linaro-precise-ubuntu-desktop-20121124-560.tar.gz

After downloading the tarball to your home directory, complete steps 1-6 to copy the file system to the ext4 partition on the SD Card.

### Step 1
Create a folder under /tmp named linaro, and copy the zipped Linaro image to it.

**Note:** You may need root privileges.

    ➜  ~ sudo mkdir -p /tmp/linaro
    ➜  ~ sudo cp linaro-precise-ubuntu-desktop-20121124-560.tar.gz /tmp/linaro/fs.tar.gz
    ➜  ~ cd /tmp/linaro
    ➜  ~ ls
    fs.tar.gz

### Step 2
Unpack the disk image using the tar command:

    ➜  linaro sudo tar xzf fs.tar.gz
    ➜  linaro ls
    binary  fs.tar.gz

### Step 3
Insert the SD Card. Unmount any automatically mounted partitions by following the procedures this guide previously [listed in step 2](https://github.com/ece-uth-embedded-systems-lab/linaro-on-zedboard/wiki/Formatting-the-SD-Card#step-2) of the *Formatting the SD Card* section.

### Step 4
Mount the SD Card to `/tmp/sd_ext4`. Make sure to replace the device node, with the device node of the ext4 partition on your SD Card.

    ➜  linaro mkdir -p /tmp/sd_ext4
    ➜  linaro sudo mount /dev/sdc2 /tmp/sd_ext4

##TODO - add output of df.

### Step 5
Use the command `rsync` to copy the root file system onto the SD card. This command will
preserve those attributes that should remain unchanged.

    ➜  linaro cd binary/boot/filesystem.dir/
    ➜  filesystem.dir pwd
    /tmp/linaro/binary/boot/filesystem.dir/
    ➜  filesystem.dir sudo rsync –a . /tmp/sd_ext4

### Step 6
Unmount before removing the SD card to make sure all the files have been synchronized to it. Unmounting /tmp/sd_ext4 may take several minutes, but you must wait to see that `umount` returns before removing the SD card.

    ➜  filesystem.dir sudo umount /tmp/sd_ext4

The Linaro file system should now be on the SD card and you are ready to build the Linux kernel.