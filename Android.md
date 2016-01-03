                 nexus | build | bootloader | TWRP | Tethering
                 :---: | :---: | :--------: | :--: | :-------:
[Nexus 7 \[2012\] (Wi-Fi)](https://developers.google.com/android/nexus/images#nakasi) | nakasi | grouper | [recovery](http://techerrata.com/browse/twrp2/grouper) | no
[Nexus 7 \[2013\] (Wi-Fi)](https://developers.google.com/android/nexus/images#razor) | razor  | flo     | [recovery](http://techerrata.com/browse/twrp2/flo) | [yes](https://support.google.com/nexus/answer/2812516?hl=en)

- [nexus images](https://developers.google.com/android/nexus/images)


---
- `adb reboot-bootloader`
- `./flash-all.sh` and wait for `finished. total time: 166.987s`

--

- `adb shell pm list packages -3 selendroid`
- `adb shell am instrument -e main_activity`
- `adb shell am force-stop my.pkg`
- `adb shell pm list instrumentation`

--

# Install sudo access

Auto root can be used without TWRP/ClockWork Mod.

- [CF-Auto-Root](http://autoroot.chainfire.eu/) [details](https://plus.google.com/+Chainfire/posts/EC5MhqFFqMK)
- `adb reboot-bootloader`
- `fastboot boot image/CF-Auto-Root-grouper-nakasi-nexus7.img`
- Install [adbd insecure](http://forum.xda-developers.com/showthread.php?t=1687590)

# Install TWRP

- `adb devices` will list the device
- `adb reboot-bootloader`
- `fastboot devices`  will list the device
- `fastboot oem unlock` unlocks the bootloader & erases all data

Flash [TWRP recovery](http://teamw.in/project/twrp2) for the specific device.

`fastboot flash recovery openrecovery-twrp-2.8.1.0-grouper.img`

Press volume down, select Recovery mode, then press power. The new recovery will be activated.

# Restore stock recovery

Unzip the nexus zip and locate recovery.img

- `adb reboot-bootloader`
- `fastboot flash recovery recovery.img`

# Deactivate setup wizard

Mounts and Storage -> mount /system

Make sure build.prop exists

`adb shell cat /system/build.prop`

Disable setupwizard as described on [xda-devs](http://forum.xda-developers.com/showthread.php?t=1909602)

```
adb shell echo "ro.setupwizard.mode=DISABLED" >> /system/build.prop
adb reboot
```