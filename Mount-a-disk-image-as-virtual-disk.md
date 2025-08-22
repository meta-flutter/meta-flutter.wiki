If you need to manage the content of a *img. or *.sdcard without write it on an extenal disk, like a USB pendrive, or a SDcard, there’s a easy way to mount that file locally on your GNU/Linux OS as virtual disk.

This operation can be done with the command “losetup“, that uses a loop device to do this operation.

To mount the image as local loop device the command is:
```
$ sudo losetup -Pf /localpath/myimagefile.sdcard
```

that associate the first free loop device on your system with your image, creating a loop device for every partition present on the image file.
As an example, I usually save image file of sdcard containinig two partitions, a “boot” partition and a “rootfs” partition and on my system I can see the two new loop devices created:
```
$ sudo fdisk -l

Device       Boot Start     End Sectors  Size Id Type
/dev/loop0p1       8192   24575   16384    8M  c W95 FAT32 (LBA)
/dev/loop0p2      24576 2236415 2211840  1.1G 83 Linux
```

These device can be than easily mounted on the system with the mount command, like a standard external device.

To umount theese loop devices, first it is necessary unmount the previous mounted partitions, that to delete the association between the image and the loop device, the command is:
```
$ sudo losetup -d /dev/loop0
```

using as parameter the name of the loop device used by the system. In case of many partitions, it is sufficient to use the name of the loop device without reference the single partition.


source: https://fcastagnotto.wordpress.com/2024/04/11/mount-a-disk-image-as-virtual-disk/