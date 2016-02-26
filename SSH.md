By default, you can get a remote shell on you smartwatch with the Android Debug Bridge tool and the "adb shell" command. However this shell suffers from a many limitations and you might prefer to get a standard SSH connection. To do so you need to setup a TCP connection with your watch. The procedure is different if you want to do it over USB or Wi-Fi (if your watch supports Wi-Fi)

SSH over USB
============
Your USB connection is currently used via adb so you have to notify the USB daemon *usb-moded* to setup a "developer connection". This is done on the watch with:

    usb_moded_util -s developer_mode

On your computer you should have noticed a new ethernet device (check your dmesg). Assign it a fix IP like 192.168.2.14 for example and wait for it to connect. You can then ssh to the watch with

    ssh ceres@192.168.2.14

/!\ Note that it currently answers "Connection refused". It should be fixed soon.

SSH over Wi-Fi
==============
Work In Progress.