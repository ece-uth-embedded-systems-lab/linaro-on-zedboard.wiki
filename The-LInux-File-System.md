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

    ➜  ~ sudo tar xzf fs.tar.gz
    ➜  ~ ls
    binary  fs.tar.gz

### Step 3
Insert the SD Card. Unmount any automatically mounted partitions by following the procedures this guide previously listed in step 2 of the *Formatting the SD Card* section.