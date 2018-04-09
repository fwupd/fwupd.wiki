## Tags
```
"DistroId": "opensuse"
"Plugin": "uefi"
"UpdateError": "*mkostemps(/boot/efi/EFI/opensuse/fw/*) failed: No such file or directory*"
```
## Summary:
The fwupdate package OpenSuSE doesn't depend on fwupdate-efi.  Updates won't work without this package installed. 

## Solution:
Install the fwupdate-efi package.