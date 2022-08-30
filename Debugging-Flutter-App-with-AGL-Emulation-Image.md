## AGL Emulation Notes

## Image Variants

1. agl-image-flutter-runtimerelease-qemux86-64-linux
2. agl-image-flutter-runtimeprofile-qemux86-64-linux
3. agl-image-flutter-runtimedebug-qemux86-64-linux

https://github.com/meta-flutter/meta-flutter/actions/workflows/kirkstone-agl-x86_64.yml

The primary different is profile and debug have SSH server, release does not.  SSH is open on port 2222.
All three have /usr/share/flutter/engine_sdk.zip installed.  This is used to determine Flutter SDK, engine version, and includes `gen_snapshot`.

When using a Flutter Workspace using the python3 script it is configured to download the latest nightly build of `agl-image-flutter-runtimedebug-qemux86-64-linux`
https://github.com/meta-flutter/meta-flutter/tree/kirkstone/tools

## Ubuntu 20 Workspace Setup

```
mkdir -p $HOME/workspace
cd $HOME/workspace
wget https://raw.githubusercontent.com/meta-flutter/meta-flutter/kirkstone/tools/flutter_workspace_config.json
curl --proto '=https' --tlsv1.2 -sSf https://raw.githubusercontent.com/meta-flutter/meta-flutter/kirkstone/tools/setup_flutter_workspace.py | python3
```

* It is expected the Ubuntu 20 machine supports hardware virtualization.

* This script will install a meta-flutter QEMU AGL image as indicated above.  To launch the emulator type `qemu_run` in which terminal had `source ./setup_env.sh` run in.

* The custom-device support is tunneled through port 2222.  The QEMU launch args sets up the NAT entries.

* Once qemu image is running connect to image using `ssh -p 2222 root@localhost who`.  This is for adding connection to ~/.ssh/known_hosts.

* After this you can navigate to your favorite app, and type `flutter run`.


## Notes

Changing AGL emulation images does require updating `~/.ssh/known_hosts` before connecting with target.


## M1 Mac

_Note: The M1 Mac would require an aarch64 QEMU image to be built.  Currently there are only x86_64 images available._