#Welcome to the i.MX53-kernel-images wiki!

### Building Barebox
Get source 
mkdir barebox && cd barebox
git clone git://git.pengutronix.de/git/barebox.git .

#Download patchfile and "extract" from html email. write to imx53-barebox-2016-04-01.patch

#Apply the patch with git apply. I couldn't make this work...
#<manually apply patch. It's small. not too bad>

export ARCH=arm
export CROSS_COMPILE=/usr/bin/arm-none-eabi- #or destination of your cross compiler

make imx_v7_defconfig

make menuconfig
	#Disable early mmu by unselecting the following:
	#General Settings-> Memory Layout -> Enable MMU early

#save the config

make

#Once complete 

ls -la images/*53*

#dd if=barebox-05112015.imximg of=/dev/sde bs=512 seek=2 skip=2

dd if=images/start_ccxmx53_512mb.pblx.imximg of=/dev/sde bs=512 seek=2 skip=2

tar jfxz debian-wheezy-7.5-armhf.com-20140603.tar.xz -C /mnt/sd-rootfs


mkdir -p /env/mnt/boot

mount the boot partition with kernel and dtb file

detect -l

find the mmc device

detect mmc <number>
(or ls /dev)

#THIS DOESN'T WORK ANY MORE
#mount /dev/disk0.0 /env/mnt/boot

browse to files

bootm -o <path-to-dtb> <path-to-kernel>



global linux.bootargs.dyn.root="root=/dev/mmcblk0p2 rootfstype=ext4 rootwait"

cd /env/mnt/boot

bootm -o imx53-ccwmx53.dtb zImage


mkdir -p /env/mnt/boot
mount /dev/disk0.0 /env/mnt/boot
global linux.bootargs.dyn.root="root=/dev/mmcblk0p2 rootfstype=ext4 rootwait"
cd /env/mnt/boot
bootm -o imx53-ccwmx53.dtb zImage


