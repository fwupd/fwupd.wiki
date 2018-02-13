### Tags
```
"DistroId": "arch"
"Plugin": "uefi"
"Error": "failed to make /boot/efi/EFI/arch/fw: No such file or directory"
"FwupdVersion": "1.0.4"

```
## Summary:
The fwupdate package version 9-3 in Arch doesn't support EFI system partition locations other than `/boot/efi`.

## Solution:
Refer to https://bugs.archlinux.org/task/55815 for remediation information.