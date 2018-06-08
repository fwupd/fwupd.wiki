Flatpaks of the standalone fwupdtool are available [here](https://people.freedesktop.org/~hughsient/temp/fwupd.flatpak).

# Installation

```
# flatpak install fwupd.flatpak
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

To install the CAB you will need to copy it to the following location:
`$HOME/.var/org.freedesktop.fwupd/`

Then execute the installation like this:
```
# flatpak run org.freedesktop.fwupd install $HOME/.var/app/org.freedesktop.fwupd/$filename
```
