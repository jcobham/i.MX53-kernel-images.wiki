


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