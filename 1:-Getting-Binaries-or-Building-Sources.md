Often times the question comes up: Should I use binaries or build the source myself? The simple answer is this: If you can get away with using the binaries, then start there. If there is something missing from the binary version you have, then consider building.

###Binaries To Run a Digi CCMX53:
>
* Barebox (2015.11) - <https://github.com/jcobham/barebox-images.git>
* GNU/RootFS (Debian Wheezie, Armv7 Hard Float)- <https://github.com/jcobham/rootfs-images.git>
* Linux Kernel (3.16 Long Term Support) - <https://github.com/jcobham/i.MX53-kernel-images.git>

###Source for those so inclined:
>
* Barebox - <git://git.pengutronix.de/git/barebox.git>
* GNU/RootFS (Debian Wheezie) - ?
* Linux Kernel (3.16 Long Term Support) - ?


Once the excutables have been obtained, lets now assemble the pieces on a bootable media. 

[[2: Preparing Your SD Card]]
