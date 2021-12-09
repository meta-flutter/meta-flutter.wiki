# STM32MP1 Disco SD Card Flashing

## Download Build Artifact

Download artifact from:
https://github.com/meta-flutter/meta-flutter/actions/workflows/dunfell-stm32mp15.yml

## Device setup

1. Connect USB-C connections on both ends of device.  The one nearest SD card is the power.

2. Set boot switches to "00" while power to device is off

3. Insert SD Card into SD slot

4. Power on device and confirm it is enumerating on host using `lsusb`.  You should see something like this:

```
    Bus 002 Device 001: ID 0483:df11 STMicroelectronics DFU in HS Mode @Device ID /0x500, @Revision ID /0x0000  Serial: 0025002B3030510D32313933
```

## STM32 CubeProgrammer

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
    ST OpenSTLinux - EGLfs - (A Yocto Project Based Distro) 3.1-snapshot stm32mp1-disco ttySTM0

    stm32mp1-disco login: root (automatic login)

    root@stm32mp1-disco:~# hostnamectl
       Static hostname: stm32mp1-disco
             Icon name: computer
            Machine ID: 85b3585870bd46ad8c2b0406d20be875
               Boot ID: 7cf8e520b3ab4c09b97eba2a09ee8aac
      Operating System: ST OpenSTLinux - EGLfs - (A Yocto Project Based Distro) 3.1-snapshot-20211111 (dunfell)
                Kernel: Linux 5.10.10
          Architecture: arm
    root@stm32mp1-disco:~# uname -a
    Linux stm32mp1-disco 5.10.10 #1 SMP PREEMPT Sat Jan 23 15:04:06 UTC 2021 armv7l armv7l armv7l GNU/Linux
```

## Tested On

* Mac Book Pro M1 Max


## Video Reference

https://www.youtube.com/watch?v=Ot8B30tc-3E

