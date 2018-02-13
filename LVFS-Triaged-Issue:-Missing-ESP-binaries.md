### Tags
```
"Plugin": "uefi"
"UpdateError": "could not find shim or fwup on ESP"

```
## Summary:
The firmware binaries are missing from the EFI system partition.
Some distributions such as Arch don't automatically install `fwup*.efi` to the EFI system partition.

## Solution:
If you're running Arch or a derivative, please refer to the [post installation steps](https://git.archlinux.org/svntogit/community.git/tree/trunk/fwupdate.install?h=packages/fwupdate) that were displayed at package installation.

If you're running a different distribution, please file a bug with your distribution to get this resolved.