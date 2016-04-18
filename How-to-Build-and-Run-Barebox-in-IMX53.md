#Welcome to the i.MX53-kernel-images wiki!

### Building Barebox
First, get source for barebox

    mkdir barebox && cd barebox
    git clone git://git.pengutronix.de/git/barebox.git .

Download patchfile and "extract" from html email. (RH - git am?)

    http://lists.infradead.org/pipermail/barebox/2016-April/026782.html

Apply the patch with git apply. (RH - I couldn't make this work...manually applied patch. It's small. not too bad)

    export ARCH=arm
    export CROSS_COMPILE=/usr/bin/arm-none-eabi- #or destination of your cross compiler

    make imx_v7_defconfig
    make menuconfig

Disable early mmu by unselecting the following "General Settings-> Memory Layout -> Enable MMU early". Save the .config file when prompted. Now, we build!
   
    make

Once your build is complete, review all the images, but specifically start_ccxmx53_512mb.pblx.imximg

    ls -la images/*53*
    ls -la images/start_ccxmx53_512mb.pblx.imximg

dd if=images/start_ccxmx53_512mb.pblx.imximg of=/dev/sde bs=512 seek=2 skip=2

tar jfxz debian-wheezy-7.5-armhf.com-20140603.tar.xz -C /mnt/sd-rootfs

---------------------------------------
INSERT THE SD CARD AND POWER THE UNIT
---------------------------------------
Stop the boot process, from the barebox console barebox@Digi CCMX53:/ 
Note: My sd card was on mmc2, yours may vary, run detect for all mmc cards

    mkdir -p /env/mnt/boot
    detect -l
    detect mmc2
    mount /dev/mmc2.0 /env/mnt/boot
    global linux.bootargs.dyn.root="root=/dev/mmcblk1p2 rootfstype=ext4 rootwait"
    cd /env/mnt/boot
    bootm -o imx53-ccwmx53.dtb zImage