Bluetooth isn't fully supported for now so this page is a quick draft for developers only. The LG G Watch uses a BCM20715 BT chip from Broadcom, this chip needs a proprietary firmware which is provided in /vendor/firmware/ by Android, this firmware can be uploaded with the brcm_patchram_plus tool. Rfkill is used to block or unblock radio communication. Once the firmware is uploaded an hci0 interface is created and can be used by hciconfig, hcitool or bluetoothctl. For example you can use the following commands on the watch via adb shell :

    rfkill unblock 0
    brcm_patchram_plus -d --enable_hci --no2bytes --patchram /vendor/firmware/BCM20715A1.hcd /dev/ttyHS99
    rfkill unblock 0
    rfkill unblock 1
    hciconfig hci0 up
    hcitool scan