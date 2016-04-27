### Building Barebox
First, get source for barebox

    mkdir barebox && cd barebox
    git clone git://git.pengutronix.de/git/barebox.git .

Then, setup your build configuration from the command line:

    export ARCH=arm
    export CROSS_COMPILE=/usr/bin/arm-none-eabi- #or destination of your cross compiler

    make imx_v7_defconfig
    make menuconfig

Disable early mmu by unselecting the following "General Settings-> Memory Layout -> Enable MMU early". Save the .config file when prompted. Now, we build!
   
Finally build barebox:

    make

Once your build is complete, review all the images, but specifically start_ccxmx53_512mb.pblx.imximg (filename is wrong)

    ls -la images/*53*
    ls -la images/cxmx53_512mb.img (filename is incorrect)

dd if=images/start_ccxmx53_512mb.pblx.imximg of=/dev/sde bs=512 seek=2 skip=2 (filename is incorrect)