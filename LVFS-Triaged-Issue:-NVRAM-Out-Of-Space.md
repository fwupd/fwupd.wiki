### Tags
```
"Protocol": "org.uefi.dbx2"
"UpdateError": "*No space left on device"

```
## Summary:
The NVRAM store is out of space, and the dbx variable cannot be written as it does not fit.

## Solution:
* Reset your system firmware to _system defaults_ and then try again
* Update your system BIOS to a newer version, or contact the OEM for further help.

## Workarounds

If resetting the system firmware does not work, and there are no firmware updates available, there are two things you can do:

* Add `DisabledPlugins=uefi_dbx` to the `[fwupd]` section in `/etc/fwupd/fwupd.conf`
* Turn off UEFI SecureBoot in your BIOS
