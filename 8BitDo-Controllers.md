Your 8BitDo controller can be detected in different modes (Windows, MacOS, Android, Switch, etc) with different key combinations. Check its manual on [the support site](http://support.8bitdo.com/) to learn how yours work. 

This page documents an experience with an **SN30 Pro/SF30 Pro controller**, but please add your experience if it was different.

You need to connect your controller via USB cable (not just Bluetooth). In my case, the controller was detected correctly in Android mode (turn it on with B + Start):
```
$ fwupdmgr get-devices
8Bitdo SN30 Pro
  DeviceId:             71413822e87deae707da948bd4b7e537af463c19
  Guid:                 1bf5ac96-99ce-54f2-abf4-7eabe6802533
  Guid:                 81becceb-f87b-5c66-b30a-b0958043d65d
  Guid:                 5bc60e62-f461-58bd-91b6-7de3392f8bd6
  Guid:                 043c7673-bd45-5e2e-b8b9-c22df2dfec2a
  Guid:                 b02f1319-c1c4-54f4-b7f2-5bb3552f6a9e
  Summary:              A redesigned classic game controller
  Plugin:               ebitdo
  Flags:                updatable|supported|needs-bootloader|registered
  Vendor:               8Bitdo
  VendorId:             USB:0x2DC8
  Version:              1.26
  Icon:                 input-gaming
  Created:              2018-09-27
```

To update to the latest firmware version, run `fwupdmgr get-updates`. This will tell you about new firmware versions which you can install by running `fwupdmgr update`.

The command line will give you instructions to start your controller in "Update mode". You need to turn the controller off (usually press Start for a few seconds), then press `L + R + Start` for a few seconds until the red led on top of the controller starts blinking. 

`fwupdmgr` begins a countdown when it prompts you to restart your controller in update mode, and then it'll stop. So you need to plug your controller in update mode before the delay is over. It used to be 20 seconds, but [was recently bumped to 40 seconds](https://github.com/hughsie/fwupd/commit/559c52ff71216ff177646e860b3024f464f5fc92). So it depends on which version of fwupdmgr you're running, but try to take less than 20 seconds to be sure.

You can either do this via the command line with fwupdmgr or if its available in your system, use the GNOME Software application too.
