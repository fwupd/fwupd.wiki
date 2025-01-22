### Tags
```
"Plugin": "uefi_dbx"
"DistributionId": "ubuntu-core"
"UpdateError": "failed to write-firmware: *failed to load /boot/efi/EFI/ubuntu/shimx64.efi*"
```

## Summary:
UDisks is now required to list, mount and check ESP volumes. Failing to check files in the ESP volumes may result in a system that is no longer possible to boot.

## Solution:
Either install the non-snap fwupd package for your distro, or update to a snap version that [includes the fix](https://github.com/canonical/snapd/pull/14541).

See also: https://github.com/fwupd/fwupd/pull/8210
