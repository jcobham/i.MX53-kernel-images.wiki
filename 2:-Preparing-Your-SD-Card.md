parted stuff... I used the Gparted GUI in mate.  From the Menu:
Gparted -> Devices -> [sdcard]

Delete everything and create a new partition. Create an 100mb MS Fat32 partition. LEAVE 10MB AT THE FRONT OF THE FIRST PARTITION FREE.
Create a second partition, this one being a ext4 partition
Create a third partition, this one being a linux swap file

Commit your changes and exit

    dd if=~/git/barebox-images/barebox-imx53-ccxmx53_512mb.img of=/dev/sdx bs=512 skip=2 seek=2 

    mkdir /mnt/sd-boot && mount /dev/sdX1 /mnt/sd-boot (? Do I need to use fuse?)
    mkdir /mnt/sd-rootfs && mount /dev/sdX2 /mnt/sd-rootfs

    cp ~/git/i.MX53-kernel-images/linux-3.18.23.zImage /mnt/boot/zImage
    cp ~/git/i.MX53-kernel-images/imx53-ccwmx53.dtb /mnt/boot

    tar jfxz debian-wheezy-7.5-armhf.com-20140603.tar.xz -C /mnt/sd-rootfs

Okay, you're on the home strech. unmount your directories and stick the sd card into your board!

    umount /dev/sdx1
    umount /dev/sdx2



