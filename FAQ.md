# UnTuyaOS3 FAQ

* [What devices work with UnTuyaOS3?](#what-devices-work-with-untuyaos3)
* [Why is there no OpenBeken firmware for T1?](#why-is-there-no-openbeken-firmware-for-t1)

## What devices work with UnTuyaOS3?

There is no simple answer for this, as the knowledge required to know generally requires serial access to the device.  A wiki page for [Device Compatibility](Device-Compatibility) has been added, but for discussion about individual devices, please see the [discussions area](../../discussions).  The short answer is most T1 (BK7238) devices, and a handful of specific BK7231N and RTL8720CF devices.

## Why is there no OpenBeken firmware for T1?

OpenBeken does not currently support the Tuya bootloader or OTA format.  Their BK7238 support is currently limited to the BDK bootloader and OTA format, which requires serial flashing for Tuya devices.  There isn't currently a way to change the bootloader via OTA.  It would technically be possible to package a special UG image, however all subsequent OTA attempts would fail, and you'd be stuck on that version.  Therefor, it is generally not advised to attempt to install OpenBeken in it's current state on Tuya based devices without serial access.