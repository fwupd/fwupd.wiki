### Tags
```
"Plugin": "uefi"
"UpdateError": "Secure boot is enabled, but shim isn't installed to the EFI system partition"

```
## Summary:
The shim binary is missing from the EFI system partition.
* Some distributions such as Arch don't automatically install shim to the EFI system partition.
* It's also possible that your EFI system partition was corrupted or you manually deleted files.

## Solution:
* If you're running Arch or a derivative, please refer to the [post installation steps](https://git.archlinux.org/svntogit/community.git/tree/trunk/fwupdate.install?h=packages/fwupdate) that were displayed at package installation.
* If you're running a different distribution, please file a bug with your distribution to get this resolved.