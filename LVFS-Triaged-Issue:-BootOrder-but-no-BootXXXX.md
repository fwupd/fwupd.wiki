### Tags
```
"Plugin": "uefi_dbx"
"UpdateError": "failed to write-firmware*: Error opening file /sys/firmware/efi/efivars/Boot200*"

```
## Summary:
There exists a boot entry in BootOrder that does not exist in reality. This firmware bug seems HP specific.

## Solution:
* Either update BootOrder to only include boot entries that exist, or update fwupd to a version that includes https://github.com/fwupd/fwupd/pull/8419 -- i.e. >= 2.0.5 or >= 1.9.29
