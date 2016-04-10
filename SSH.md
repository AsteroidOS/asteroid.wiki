By default, you can get a remote shell on you smartwatch with the Android Debug Bridge tool and the "adb shell" command. However this shell suffers from a many limitations and you might prefer to get a standard SSH connection. To do so you need to setup a TCP connection with your watch. The procedure is different if you want to do it over USB or Wi-Fi (if your watch supports Wi-Fi)

### SSH over USB
Your USB connection is currently used via adb so you have to notify the USB daemon *usb-moded* to setup a "developer connection". This is done on the watch with:

    usb_moded_util -s developer_mode

On your computer you should have noticed a new ethernet device (check your dmesg). Assign it a fix IP like 192.168.2.14 for example and wait for it to connect. You can then ssh to the watch with

    ssh ceres@192.168.2.14

/!\ Note that it currently answers "Connection refused". It should be fixed soon.

### SSH over Wi-Fi

Dropbear is already running on the watch so we just need an IP address configured to connect.

Ensure wireless drivers are enabled for the watch.

Build your `asteroid-image` with iproute2 and wpa-supplicant. In `meta-{watch}-hybris/conf/machine/{watch}.conf` add `iproute2` and `wpa-supplicant` to `IMAGE_INSTALL`:
```
IMAGE_INSTALL += "android-tools android-system msm-fb-refresher brcm-patchram-plus iproute2 wpa-supplicant"
```

Once your image is installed on the watch, open up an `adb shell`:
```
# mkdir /etc/wpa_supplicant
# cp /etc/wpa_supplicant.conf /etc/wpa_supplicant/wpa_supplicant-wlan0.conf
# systemctl enable --now wpa_supplicant@wlan0
# wpa_cli
> scan
> scan_results
> add_network
> set_network X ssid "MYSSID"
> set_network X psk "MYPSK"
> enable_network X
> select_network X
> save_config
# ip a show dev wlan0
```

The watch should automatically get an IPv6 address from your network or you can set a static IPv4. You can disconnect from adb and connect via SSH.

By default, there is no `root` or `ceres` password, and no firewall rules.