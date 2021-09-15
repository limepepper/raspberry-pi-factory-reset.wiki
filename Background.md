
A typical raspbian image contains 2 partitions, one with the boot partition
and the other with the root partition containing the OS. 




Upon first booting,
raspbian expands the root partition as to completely fill the available space
in the sdcard.

This script modifies the rasbian image file to add the following features:

1. Adds a 3rd partition used for recovery containing a pristine copy of Pi OS
2. Adds a utility to the boot partition to call a factory-reset which initiates
rollback.
