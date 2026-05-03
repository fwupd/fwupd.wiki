### Tags
```
"Plugin": "uefi_dbx"
"UpdateError": "failed to write data to efivarfs: Error writing to file descriptor*"

```
## Summary:
Some system firmware does not accept a new dbx update.

## Solution:
* Reset your system firmware to _system defaults_ and then try again
* Update your system BIOS to a newer version, or contact the OEM for further help.

## Workarounds

If resetting the system firmware does not work, and there are no firmware updates available, there are three things you can do:

* Submit a pull request ([a good example](https://github.com/fwupd/fwupd/pull/8885)) to tell fwupd to ignore machines of this type. Use `sudo fwupdtool hwids` to find the CHIDs to use.
* Add `DisabledPlugins=uefi_dbx` to the `[fwupd]` section in `/etc/fwupd/fwupd.conf`
* Turn off UEFI SecureBoot in your BIOS
* What I found the issue to be did not involve resetting the BIOS. The fix was to clear the secure boot keys and then immediately reload the base keys. This worked on a Asus P8H67-I motherboard where unplugging the computer and pulling the CMOS battery backup did nothing to fix the issue.
