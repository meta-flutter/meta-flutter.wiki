# Flashing Image

## Download Build Artifact

Download and extract artifact.  

Artifact can be found here:
https://github.com/meta-flutter/meta-flutter/actions/workflows/dunfell-stm32mp15.yml

## STM32MP1 Disco SD Card Flashing

### Image SD card via dd

#### Create raw image

Navigate to root of extracted build artifact

Run
```
$ ./scripts/create_sdcard_from_flashlayout.sh ./flashlayout_st-image-weston/trusted/FlashLayout_sdcard_stm32mp157c-dk2-trusted.tsv 
Create Raw empty image: ./flashlayout_st-image-weston/trusted/../../FlashLayout_sdcard_stm32mp157c-dk2-trusted.raw of 1536MB
Create partition table:
[CREATED] part 1:    fsbl1 [partition size 256.0 KiB]
[CREATED] part 2:    fsbl2 [partition size 256.0 KiB]
[CREATED] part 3:      fip [partition size 4.0 MiB]
[CREATED] part 4:     boot [partition size 64.0 MiB]
[CREATED] part 5: vendorfs [partition size 16.0 MiB]
[CREATED] part 6:   rootfs [partition size 746.0 MiB]
[CREATED] part 7:   userfs [partition size 705.5 MiB]

Partition table from ./flashlayout_st-image-weston/trusted/../../FlashLayout_sdcard_stm32mp157c-dk2-trusted.raw

Populate raw image with image content:
[ FILLED ] part 1:    fsbl1, image: arm-trusted-firmware/tf-a-stm32mp157c-dk2-sdcard.stm32 
[ FILLED ] part 2:    fsbl2, image: arm-trusted-firmware/tf-a-stm32mp157c-dk2-sdcard.stm32 
[ FILLED ] part 3:      fip, image: fip/fip-stm32mp157c-dk2-trusted.bin 
[ FILLED ] part 4:     boot, image: st-image-bootfs-openstlinux-weston-stm32mp1-disco.ext4 
[ FILLED ] part 5: vendorfs, image: st-image-vendorfs-openstlinux-weston-stm32mp1-disco.ext4 
[ FILLED ] part 6:   rootfs, image: st-image-weston-openstlinux-weston-stm32mp1-disco.ext4 
[ FILLED ] part 7:   userfs, image: st-image-userfs-openstlinux-weston-stm32mp1-disco.ext4 

###########################################################################
###########################################################################

RAW IMAGE generated: ./flashlayout_st-image-weston/trusted/../../FlashLayout_sdcard_stm32mp157c-dk2-trusted.raw

WARNING: before to use the command dd, please umount all the partitions
	associated to SDCARD.
    sudo umount `lsblk --list | grep mmcblk0 | grep part | gawk '{ print $7 }' | tr '\n' ' '`

To put this raw image on sdcard:
    sudo dd if=./flashlayout_st-image-weston/trusted/../../FlashLayout_sdcard_stm32mp157c-dk2-trusted.raw of=/dev/mmcblk0 bs=8M conv=fdatasync status=progress

(mmcblk0 can be replaced by:
     sdX if it's a device dedicated to receive the raw image 
          (where X can be a, b, c, d, e)

###########################################################################
###########################################################################
```

#### Write raw image to SD Card

Find state and name of SD card plugged into host.  On Mac use `diskutil list`, and on Ubuntu/Fedora use `lsblk`.

Unmount any partitions that are mounted on device using `sudo unmount /run/media/joel/boot`, etc

Write raw image create in above step

```
sudo dd if=FlashLayout_sdcard_stm32mp157c-dk2-trusted.raw of=/dev/sdb
```

Power off device, insert SD card, and power on device.

## Flashing via STM32 CubeProgrammer (Mac OSX)

### Device setup

1. Connect USB-C connections on both ends of device.  The one nearest SD card is the power.

2. Set boot switches to "00" while power to device is off

3. Insert SD Card into SD slot

4. Power on device and confirm it is enumerating on host using `lsusb`.  You should see something like this:

```
    Bus 002 Device 001: ID 0483:df11 STMicroelectronics DFU in HS Mode @Device ID /0x500, @Revision ID /0x0000  Serial: 0025002B3030510D32313933
```

### STM32 CubeProgrammer

1. Download and install STM32 CubeProgrammer:  https://www.st.com/en/development-tools/stm32cubeprog.html

2. Select USB, DFU device `USB1`, and select Connect.

3. Navigate to the root of the build artifact folder.  Select .tsv file from one of the flashlayout_st-image-core/* folders.

4. Update binaries path to point to root of the build artifact folder

5. Click Download.  This will write the SD card, and status update is reflected on the device screen.

Power Cycle between image downloads.

Once done flashing SD card, set both boot switches to "11", and power cycle the device.


## Access Terminal

1. Connect micro USB cable from host to STLink connection on device.

2. Open serial terminal on the enumerated serial port @ 115200 8N1

```
    brew install minicom
    minicom -D tty.usbmodem1202 -b 115200

    ...
    root@stm32mp1-disco:/usr/bin# hostnamectl
       Static hostname: stm32mp1-disco
             Icon name: computer
            Machine ID: 4a3c4f85e9104841ac3860d59d52f4e0
               Boot ID: 08b088bd05ea485aa9e7e6ad5427db7c
      Operating System: ST OpenSTLinux - Weston - (A Yocto Project Based Distro) 3.1-snapshot-20211210 (dunfell)
                Kernel: Linux 5.10.10
          Architecture: arm
    root@stm32mp1-disco:/usr/bin# uname -a
    Linux stm32mp1-disco 5.10.10 #1 SMP PREEMPT Sat Jan 23 15:04:06 UTC 2021 armv7l armv7l armv7l GNU/Linux
```

## Debugging with Custom Device

```
{
  "custom-devices": [
    {
      "id": "stm32mp1-disco",
      "label": "STM32MP1 Disco",
      "sdkNameAndVersion": "STM32MP1 Discovery Board",
      "platform": "linux-arm64",
      "enabled": true,
      "ping": [
        "ping",
        "-c",
        "1",
        "-W",
        "400",
        "stm32mp1-disco"
      ],
      "pingSuccessRegex": "ttl=",
      "postBuild": null,
      "install": [
        "scp",
        "-r",
        "-o",
        "BatchMode=yes",
        "${localPath}",
        "root@stm32mp1-disco:/tmp/${appName}"
      ],
      "uninstall": [
        "ssh",
        "-o",
        "BatchMode=yes",
        "root@stm32mp1-disco",
        "rm -rf \"/tmp/${appName}\""
      ],
      "runDebug": [
        "ssh",
        "-o",
        "BatchMode=yes",
        "root@stm32mp1-disco",
        "kill -9 `pidof homescreen` || true && XDG_RUNTIME_DIR=/run/user/0 /usr/bin/homescreen --w=800 --h=480 --f --a=/tmp/${appName} --observatory-host=192.168.0.85"
      ],
      "forwardPort": null,
      "forwardPortSuccessRegex": "Linux",
      "screenshot": null
    }
  ]
}
```

The only configuration I found to work is using fixed IP address via `--observatory-host=192.168.0.85`.  This is the IPv4 address of `stm32mp1-disco.local`.  Using `0.0.0.0` has no impact, and no configuration of port forwarding worked as expected.  This may be isolated to using Mac OSX as host.  Port forwarding may work fine on Ubuntu, Fedora, etc (TBD).

A number of the commands via debug menu will cause a crash.

## Flutter Application Load time on Discovery Unit

Launching ivi-homescreen + engine runtime=debug + Flutter Gallery takes ~23 seconds to load.  I suspect the bottleneck is due to slow SD performance.  I suspect a system that implements storage via eMMC will load at a much more reasonable speed.  I would never suggest implementing a system that runs off of an SD card, ever.

## Tested On

* Mac Book Pro M1 Max

## References

https://wiki.st.com/stm32mpu/wiki/How_to_populate_the_SD_card_with_dd_command

https://www.youtube.com/watch?v=Ot8B30tc-3E
