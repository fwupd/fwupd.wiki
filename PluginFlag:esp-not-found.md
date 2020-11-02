# Background

At startup fwupd checks to see if the ESP partition can be found using UDisks. The UEFI plugin requires write access to the ESP (although the ESP doesn't have to be mounted at startup) and the ESP is not available it will fail to start up and a message is shown with a link to this page.

The `WARNING: UEFI ESP partition not detected or configured` will show if there was no ESP configured.

To debug, you can use `sudo /usr/bin/fwupdtool esp-list --verbose` and most commonly you'll see a warning about `GDBus.Error:org.freedesktop.DBus.Error.ServiceUnknown: The name org.freedesktop.UDisks2 was not provided by any .service files` -- in this case you can either install UDisks and restart your computer, or manually set `OverrideESPMountPoint` in `/etc/fwupd/uefi.conf`.

**NOTE:** If not using udisks then fwupd will be unable to mount and unmount the ESP as required. In this case the ESP should be mounted at startup, before fwupd is loaded and then remain mounted.
