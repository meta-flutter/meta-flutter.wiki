# Working with NetworkManager

## Enable your WiFi device

Show status
```
nmcli dev status
```

Show radio state
```
nmcli radio wifi
```

Turn on radio if off
```
nmcli radio wifi on
```

## Identify an Access Point
```
nmcli dev wifi list
```

## Connect to SSID with password
```
nmcli dev wifi connect <ssid> password "<password"
```

## Connect to SSID without password
```
nmcli dev wifi connect <ssid>
```