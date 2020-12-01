### Tags
```
"Plugin": "synaptics*"
"UpdateError": "device ID * was not found"

```
## Summary:
The wrong plugin was being used to flash the firmware update for the MST hub.  This is an unintended behavior in older fwupd versions.

## Mitigation:
Code has been included in the [1.5.X](https://github.com/fwupd/fwupd/commit/838ae163e33edff682874ef0930f24da58643662#diff-9a5b07c246d05444f08eb61575c60e1b66121d1cd1740d4ae2f6983fdf8e6e49), [1.4.x](https://github.com/fwupd/fwupd/commit/1e9118726ff9fce15241c6ef9fe1ef81a87e32e7) and [1.3.X](https://github.com/fwupd/fwupd/commit/545edc55a8a5151a97463b3b330be585afa3ebc3) branches that will prevent the Synaptics MST plugin from performing updates.  Updates will be performed using the dell-dock plugin.

## Solution
Perform the upgrade a second time, or update to a newer version of fwupd.
The solution is included in the following fwupd versions:
```
1_3_X: 1.3.12
1_4_X: 1.4.3
1_5_X: 1.5.0
```