# Image Environmental Variable

To set variable that exists when the target image boots up.  Use the following pattern in image recipe or in local.conf

```
set_xdg_config_home_env(){
    mkdir -p ${IMAGE_ROOTFS}/etc/profile.d 
    echo "export XDG_CONFIG_HOME=${datadir}/X11" > ${IMAGE_ROOTFS}/etc/profile.d/set_xdg_config_home
}

ROOTFS_POSTPROCESS_COMMAND += "set_xdg_config_home_env;"
```