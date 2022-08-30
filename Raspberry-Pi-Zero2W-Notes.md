## Testing Profile Connectivity

profile image:
```
https://github.com/meta-flutter/meta-flutter/actions/runs/2952283378
```

Flutter Workspace (see tools/README.md for more info)
```
https://github.com/meta-flutter/meta-flutter/blob/kirkstone/tools/setup_flutter_workspace.py
https://github.com/meta-flutter/meta-flutter/blob/kirkstone/tools/flutter_workspace_config.json
```

custom-device config `pi-zero2w-weston`

https://github.com/meta-flutter/meta-flutter/blob/kirkstone/tools/flutter_workspace_config.json#L118

Target Command in Weston Terminal window
```
flutter-auto --b=/usr/local/flutter/gallery --f --observatory-host=0.0.0.0 --observatory-port=1234
```

Host Terminal Window
```
$ cd ${FLUTTER_WORKSPACE}
$ source ./setup_env.sh
$ code .
```

Open VS Code Terminal Window
```
$ cd app/gallery
$ flutter pub get
$ flutter attach --device-id=pi-zero2w-weston --debug-url http://192.168.0.105:1234/hJukL39VGVc= -vv
```

Look at target side Flutter debug message for observatory URL.  Use this URL in above attach command.
