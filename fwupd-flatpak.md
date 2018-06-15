Flatpaks of the standalone fwupdtool are available [here](https://people.freedesktop.org/~hughsient/temp/fwupd.flatpak).

# Installation

```
# flatpak install fwupd.flatpak
```


**Note:** some distributions, such as Red Hat Enterprise Linux 7.x (and clones) may require manual addition of Gnome flatpak repositories before you can install the fwupd flatpak. The following should suffice in such cases:

```
# flatpak remote-add --from gnome https://sdk.gnome.org/gnome.flatpakrepo
```

# Usage
Fwupdtool exercises all plugins available for fwupd, but must be executed as root.  It doesn't support network access so CAB files must be downloaded in advance.

## Supported devices
To see the devices supported:
```
# flatpak run org.freedesktop.fwupd get-devices
```

## Installing CAB files
Visit https://fwupd.org and manually download an applicable CAB file.

To install the CAB you will need to copy it your `XDG_DOWNLOAD_DIR`
```
cp firmware.cab $XDG_DOWNLOAD_DIR
```

Then execute the installation like this:
```
# flatpak run org.freedesktop.fwupd install $XDG_DOWNLOAD_DIR/firmware.cab
```
