### Tags
```
"Plugin": "uefi_dbx"
"DistributionId": "ubuntu-core"
"UpdateError": "failed to write-firmware: *failed to load /boot/efi/EFI/ubuntu/shimx64.efi*"
```

## Summary:
fwupd has to use an out-of-band interface to update the dbx efivar on systems with snap.

## Solution:
Either install the non-snap fwupd package for your distro, or update to a snap version that [includes the fix](https://github.com/canonical/snapd/pull/14541).

See also: https://github.com/fwupd/fwupd/pull/8210
