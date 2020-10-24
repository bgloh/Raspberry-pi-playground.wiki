### Raspberry PI usb connection
`ssh pi@raspberrypi.local
`
<br>
### Raspberry PI wifi setting
/etc/wpa_supplicant/wpa_supplicant.conf (NEW SETTING FOR 2019 Raspian)
```bash

ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=US

network={
        ssid="netWeeN"
        psk="car391133"
}
```
/etc/network/interfaces
```bash
source-directory /etc/network/interfaces.d
```

### Multi wifi settings
First, edit file /etc/wpa_supplicant/wpa_supplicant.conf
```bash
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
	ssid="SSID_1"
	psk="PASSWORD_1"
}
network={
        ssid="SSID_2"
        psk="PASSWORD_2"
}
```

Second, edit file /etc/network/interfaces


```bash
# The loopback network interface
auto lo
iface lo inet loopback

# The primary wired network interface
iface eth0 inet dhcp

# The wireless network interface
allow-hotplug wlan0
iface wlan0 inet manual
wpa-roam /etc/wpa_supplicant/wpa_supplicant.conf

# Default
iface default inet dhcp
```