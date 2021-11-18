# Flashing Raspberry Pi SD card image from Action Build Artifact

Process known to work on Linux and MacOSX

## Install Intel's bmap-tools

Ubuntu: `sudo apt-get install bmap-tools`

Or if your target doesn't have a package available install from repo

https://github.com/intel/bmap-tools

## Download and extract Artifact

https://github.com/meta-flutter/meta-flutter/actions

Select build type to download selecting workflow name that closest matches desired target

For Example "rpi-zero2w-64"

Select the latest "green" run.

Scroll down and click "zero2w-drm-honister-sdimage" link.

Unzip zip file to desired location.

Open terminal window and navigate to folder that has extracted contents.


## Determine SD card device on Host

Ubuntu

Before plugging in SD card into host list block devices using

    lsblk

Plug in device and again list block devices using

    lsblk
    
Deductive logic will tell you device path of what you just plugged in.

## Unmount any partitions that are mounted on device

    sudo umount /run/media/joel/boot
    sudo umount /run/media/joel/root
    
Confirm nothing is mounted on device before continuing, or write step will fail.

## Copy image to SD card

Using device determined from above replace `{x}` with letter of device.  MacOSX uses number opposed to letter.

    sudo bmaptool copy core-image-minimal-raspberrypi0-2w-64.wic.bz2 /dev/sd{x}

For MacOSX use /dev/rdisk`{x}` instread of /dev/disk`{x}`.  r = raw

