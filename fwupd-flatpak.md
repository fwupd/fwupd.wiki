Flatpaks of the standalone fwupdtool are available on Flathub.

# Pre-requisites
Make sure that the Flathub repository has been enabled.

```
$ flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```

# Installation

```
# flatpak install flathub org.freedesktop.fwupd
```

# Usage
Fwupdtool exercises all plugins available for fwupd, but must be executed as root.  It doesn't support network access so CAB files must be downloaded in advance.

## Supported devices
To see the devices supported:
```
# sudo -i flatpak run org.freedesktop.fwupd get-devices
```

## Installing CAB files
Visit https://fwupd.org and manually download an applicable CAB file.

To install the CAB you will need to copy it your `XDG_DOWNLOAD_DIR`
```
cp firmware.cab $XDG_DOWNLOAD_DIR
```

Then execute the installation like this:
```
# sudo -i flatpak run org.freedesktop.fwupd install $XDG_DOWNLOAD_DIR/firmware.cab
```
