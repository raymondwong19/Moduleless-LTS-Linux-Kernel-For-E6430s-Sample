I have a Librebooted Latitude E6430 for schoolwork purposes.
Here is a sample of a portable x86_64 configuration for the LTS kernel (currently 6.12) that does not use modules and specifically has what is needed for my E6430 (i5-3340M) to operate in one binary.
However you know, E6430s are generally the same even if CPU numbers differ.

It is particularly useful for changing environments or that decoupled squashfs you might be trying to boot, but can't afford to put a /lib/modules in it. Wi-Fi does work, but it wants iwlwifi-6000g2a-6.ucode to be placed in the root of the kernel
build directory so it can also be merged into the kernel.

Overall it's a minimalistic kernel with no modules solely to provide acceptable functionality for a Librebooted E6430, no more than that. It's a old and big ugly laptop, yet it's charm is indeed, that it is such well known mechanically...
