Often times the question comes up: Should I use binaries or build the source myself? The simple answer is this: If you can get away with using the binaries, then start there. If there is something missing from the binary version you have, then consider building.

For this project, just create a directory called git and cd into it. Then run git clone <projectlink> 
###Binaries To Run a Digi CCMX53:

### Barebox (2015.11) 
    git clone https://github.com/jcobham/barebox-images

There are two Barebox configuration for the IMX53 SOM based on memory size: 1GB and 512MB. The development board typically came with 512MB. 
* 512Mb: barebox-imx53-ccxmx53_512mb.img
* 1Gb: barebox-imx53-ccxmx53_1gib.img

The sources are available using 
    git clone <git://git.pengutronix.de/git/barebox.git>
or can be found mirrored in github using a general search. The link in jcobham is not current, but was working at the time of this writing. Build instructions are here [[How To: Build Barebox for IMX53]]

### Root Filesystem 
    git clone https://github.com/jcobham/rootfs-images

Your root file system will contain all the programs you want to run. This system uses the GNU/RootFS from Debian (Wheezie, Armv7 Hard Float)

(Source Code?)

### Linux Kernel 
    git clone https://github.com/jcobham/i.MX53-kernel-images

Linux Kernel (3.16 Long Term Support) You will need a kernel that communicates directly with the hardware. This kernel includes all the required drivers so no loadable modules are needed (that's why it's a single file). However, we do require a device mapping called a device tree binary. The file is included in the repository as well.

(Source Code?)

**Next Steps...**
Now that the excutables have been obtained, lets assemble the pieces on a bootable media. [[2: Preparing Your SD Card]]
