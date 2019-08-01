
/etc/wpa_supplicant/wpa_supplicant.conf (NEW SETTING FOR 2019 Raspian)
```bash

ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=US

network={
        ssid="netWeeN"
        psk="car391133"
        key_mgmt=WPA-PSK
}
```


