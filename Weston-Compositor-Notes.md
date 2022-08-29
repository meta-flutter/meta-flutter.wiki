Weston is the reference implementation of a Wayland compositor, as well as a useful environment in and of itself.

Out of the box, Weston provides a very basic desktop, or a full-featured environment for non-desktop uses such as automotive, embedded, in-flight, industrial, kiosks, set-top boxes and TVs. It also provides a library allowing other projects to build their own full-featured environments on top of Weston's core.

The core focus of Weston is correctness and reliability. Weston aims to be lean and fast, but more importantly, to be predictable. Whilst Weston does have known bugs and shortcomings, we avoid unknown or variable behaviour as much as possible, including variable performance such as occasional spikes in frame display time.

Weston and libweston are not suitable for memory constrained environments where the compositor is expected to continue running even in the face of trivial memory allocations failing. If standard functions like malloc() fail for small allocations, [you can expect libweston to abort](https://gitlab.freedesktop.org/wayland/weston/-/issues/631).

### Minimum requirement for running Wayland based apps
Prior to launch Wayland based apps there are two checks you can make
1. `env | grep XDG`
   XDG_RUNTIME should be set to a valid path
2. `echo $WAYLAND_DISPLAY`
   Should be set.

_**Notes:**_
Weston is usually launched under session other than root.  You should be launching Wayland based app from the user that is running the Weston compositor.  For most Weston enabled OS images, the user will be `weston`.  Running Weston as root is frowned upon, and generally indicates something is wrong with the image.

### Systemd Commands

#### Check status
```
# systemctl status weston
```

#### Disable Weston
```
# systemctl disable weston
# reboot
```

#### Enable Weston
```
# systemctl enable weston
# reboot
```

### Environmental Variables

$WAYLAND_DISPLAY

This tells Wayland clients which Wayland compositor to connect to. If it is not set, clients will try wayland-0 as a fallback. WAYLAND_DISPLAY is normally the name of a socket in XDG_RUNTIME_DIR, but it can also be an absolute path to a socket anywhere.

Compositors generally also respect WAYLAND_DISPLAY if set. Some will use wayland-0 by default, and others wayland-1. If its default display is already taken, a compositor will either count up until they find a free one or fail to start. Note that the wayland-[0-9] pattern is common, but compositors can create their display with whatever name they like.

If you want to make absolutely sure an app isn’t running on Wayland, launch it with WAYLAND_DISPLAY set to something that definitly doesn’t exist. I use WAYLAND_DISPLAY=no for this.

$XDG_RUNTIME_DIR

The directory where the Wayland display socket is created. Generally set to /run/user/1000. You can see what displays are currently open by running ls $XDG_RUNTIME_DIR/wayland-* (assuming compositors are using the wayland- prefix). lsof $XDG_RUNTIME_DIR/wayland-* will give you additional information, including showing which compositor is running on which display.

$WAYLAND_DEBUG

This causes libwayland to dump protocol messages to stderr. If it’s set to 1, all messages are dumped. If instead it’s set to client or server, only messages coming from that type of connection are shown.

For normal apps server will show nothing and client will show all output. Servers can, however, use both the client and server library, and for that the filtering is useful. For example, a server may run as a client inside another Wayland compositor or it may connect to itself to provide a desktop background. In both cases it opens client connections you might want to filter out.

This variable is useful for checking if a client is using Wayland, but reading the output raw is not an enjoyable experience. If you’re trying to actually understand what’s going on, I suggest using my [wayland-debug 54](https://github.com/wmww/wayland-debug) tool.

$XDG_SESSION_TYPE

This effects Qt (if QT_QPA_PLATFORM is unset) and other non-GTK toolkits. Can be x11 or wayland.