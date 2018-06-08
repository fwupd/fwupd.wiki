# Summary
fwupd snaps are currently published to the the edge channel of the global snap store.

These snaps are limited in functionality.
1. They are only built with `fwupdtool`, a tool that can be used to flash using all supported fwupd plugins.
2. The contained `fwupdtool` can only be run as root.
3. Updates need to be performed offline.  They can't automatically be pulled from LVFS.

# Usage
## Installation

Snaps that track fwupd master are published to the edge channel.
To install:
```
# snap install fwupd --edge --devmode
```
## Querying devices

To query supported devices and firmware installed on them:
```
# sudo fwupd.fwupdtool get-devices
```
## Updating devices

To update a device, you will need to manually download the .CAB file with an update for your device from https://fwupd.org.

Note: firmware files must be saved in your home directory or to `/root/snap/fwupdtool/common` to be processed by the `fwupdtool` from snap.

a. Download the CAB from LVFS to somewhere in your home directory

or:

b. Copy the CAB file to `/root/snap/fwupdtool/common`
```
# sudo mkdir -p /root/snap/fwupdtool/common
# sudo cp firmware.cab /root/snap/fwupdtool/common
```
1. Install the update
```
# sudo fwupd.fwupdtool $HOME/firmware.cab
```
