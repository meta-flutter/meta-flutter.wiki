# Wayland Keyboard Configuration

Wayland uses libxkbcommon for Keyboard support

libxkbcommon searches the following paths for XKB configuration files:

    $XDG_CONFIG_HOME/xkb/, or $HOME/.config/xkb/ if the $XDG_CONFIG_HOME environment variable is not defined
    $HOME/.xkb/
    $XKB_CONFIG_EXTRA_PATH if set, otherswise <sysconfdir>/xkb (on most distributions this is /etc/xkb)
    $XKB_CONFIG_ROOT if set, otherwise <datadir>/X11/xkb/ (path defined by the xkeyboard-config package, on most distributions this is /usr/share/X11/xkb)

A keymap created with xkb_keymap_new_from_names() will look up those paths in order until the required data is found.

**Note: Where libxkbcommon runs in a privileged context, only the system (datadir) path is available.**

Each directory should have one or more of the following subdirectories:

    compat
    geometry (libxkbcommon ignores this directory)
    keycodes
    rules
    symbols
    types


[libxkbcommon user configuration documentation](https://xkbcommon.org/doc/current/md_doc_user_configuration.html)

To include keyboard profiles in Yocto image, include the recipe `xkeyboard-config` in your image.

Example
```
echo 'IMAGE_INSTALL:append = " xkeyboard-config' >> ./conf/local.conf
```

https://www.freedesktop.org/wiki/Software/XKeyboardConfig/
