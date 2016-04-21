So, we need to set up the SD card to have 10 MB of blank space at the front, then a small 100Mb Fat32 partition to hold our kernel image and the device tree binary file (dtb), then a regular linux partition for our rootfs. 

To set up my disk I cheated and used the Gparted GUI in mate.  From the Menu:
Gparted -> Devices -> [sdcard]

Delete everything and create a new partition table. 
* Create an 100mb MS Fat32 partition. LEAVE 10MB AT THE FRONT OF THE FIRST PARTITION FREE.
* Create a second partition, this one being a ext4 partition
* Create a third partition, this one being a linux swap file

Now commit your partition changes and exit. You are done formatting your disk.  

Now we need to get all our binaries onto the sd card (I don't remember which commands required sudo). 

    dd if=~/git/barebox-images/barebox-imx53-ccxmx53_512mb.img of=/dev/sdx \
    bs=512 skip=2 seek=2 


    #Does this require fuse?
    sudo mkdir /mnt/sd-boot && sudo mount /dev/sdX1 /mnt/sd-boot 
    sudo mkdir /mnt/sd-rootfs && sudo mount /dev/sdX2 /mnt/sd-rootfs

    cp ~/git/i.MX53-kernel-images/linux-3.18.23.zImage /mnt/boot/zImage
    cp ~/git/i.MX53-kernel-images/imx53-ccwmx53.dtb /mnt/boot

    tar jfxz debian-wheezy-7.5-armhf.com-20140603.tar.xz -C /mnt/sd-rootfs

Okay, you're on the home strech. unmount your directories and stick the sd card into your board!

    sudo umount /dev/sdx1
    sudo umount /dev/sdx2

[[3: Running Your Board]]

