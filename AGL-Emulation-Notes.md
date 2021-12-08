## AGL Emulation Notes

### AGL Image variants
1. agl-image-flutter-qemux86-64-linux
   Flutter Engine runtime=release
2. agl-image-flutter-profile-qemux86-64-linux
   Flutter Engine runtime=profile.  Enables tool connectivity on port 1234.
3. agl-image-flutter-debug-qemux86-64-linux
   Flutter Engine runtime=debug.  Enables tool connectivity on port 1234.

## Emulation image

* Download and extract latest debug image here:
  https://github.com/meta-flutter/meta-flutter/actions/workflows/dunfell-agl-x86_64.yml

* Setup emulation environment per this page
  https://docs.automotivelinux.org/en/lamprey/#0_Getting_Started/1_Quickstart/Using_Ready_Made_Images

* Note: Ensure your launch configuration maps development host 2222 to target 22.  This happens via `-netdev user,id=net0,hostfwd=tcp::2222-:22`, and is automatic if you follow the directions in the above link.

* Launch image and enter `root` when prompted for login.  The image is setup by default for a blank password.

## Debug Connectivity / Custom Device Support

* To enable ssh and scp commands as user weston, clear the password for weston as root

```
ssh -p 2222 -o BatchMode=yes root@localhost passwd -d weston
```

Or from device

```
# passwd -d weston
```

* Once image is running copy custom_device.json from target image to your development host.  Presuming you have already installed ran Flutter tooling prior.  Otherwise you may need to issue `mkdir -p ~/.config/flutter`

  _***Note: this step will overwrite existing file if present***_

```
scp -P 2222 root@localhost:/usr/share/homescreen/custom_devices.json ~/.config/flutter/
```

* If your Flutter SDK on host is not out of sync with the target build you can do this:

    flutter channel dev
    flutter upgrade

* If your Flutter SDK on the development host is newer that that what the target has, you will need to install the AGL SDK, source the SDK environment, add flutter/bin to your path, and continue.  Debug SDK is available from same location you downloaded AGL image from.

### Setup custom device support on development host
```
    flutter --enable-custom-devices
    flutter custom-devices list
```
Enter your favorite project directory
```
    flutter build bundle
    flutter run --debug
```

## Tested environments

* Mac Book Pro (x86_64) using [UTM](https://mac.getutm.app)

* Fedora 34 (x86_64) using command line qemu per AGL docs

* Ubuntu 20 (x86_64) using command line qemu per AGL docs

* Mac (M1/M1Max) - use the aarch64 build.  Will provide qemu-aarch64 command sequence once I sort it out.