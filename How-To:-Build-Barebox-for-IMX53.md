### Building Barebox
First, get source for barebox

    mkdir barebox && cd barebox
    git clone git://git.pengutronix.de/git/barebox.git .

Download patchfile and "extract" from html email. Basically you need to copy the "patch info between the two ---- marks" it into a file named barebox.patch. (Ya, I know it's budget. Jason sez hez gettin too it!)

    http://lists.infradead.org/pipermail/barebox/2016-April/026782.html

Apply the patch with git apply. (RH - I couldn't make this work so I manually applied patch. It's small. not too bad)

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