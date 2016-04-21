### Prerequisites:
- You must be able to phsyically connect the board to a network that has a DHCP service running. 
- You must have a serial connection to the board. Typically this is done using a serial to usb convert with a serial cable. [example at amazon](http://www.amazon.com/USA19HS-USB-High-Speed-Serial-Adapter/dp/B007WM18T6/ref=pd_sim_sbs_147_2/182-3232223-8999942?ie=UTF8&dpID=31XLWWYgN8L&dpSrc=sims&preST=_AC_UL160_SR160%2C160_&refRID=06DW4G354ZKDA3N7GQTQ)

###Booting

Connect to your board using screen:

    sudo screen /dev/ttyUSB0 115200

**Inser the SD card and power the unit. Stop the boot process before the count completes**

You will see a barebox console

    barebox@Digi CCMX53:/

Run the following commands (Note: My sd card was on mmc2, yours may vary)

	mkdir -p /env/mnt/boot
	detect -l
	detect mmc2
	mount /dev/mmc2.0 /env/mnt/boot
	global linux.bootargs.dyn.root="root=/dev/mmcblk0p2 rootfstype=ext4 rootwait"
	cd /env/mnt/boot
	bootm -o imx53-ccwmx53.dtb zImage

Happy Hunting!