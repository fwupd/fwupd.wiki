### Tags
```
"Plugin": "uefi"
"UpdateError": "could not find shim or fwup on ESP"

```
## Summary:
The firmware binaries are missing from the EFI system partition.
* Some distributions such as Arch don't automatically install `fwup*.efi` to the EFI system partition.
* It's also possible that your EFI system partition was corrupted or you manually deleted files.
* It's also possible that `fwup*.efi` is not signed.

## Solution:
You can fix this by manually copying the `fwup*.efi` binary to the EFI system partition.
* If you're running Arch or a derivative, please refer to the [post installation steps](https://git.archlinux.org/svntogit/community.git/tree/trunk/fwupdate.install?h=packages/fwupdate) that were displayed at package installation.
* If your're running Ubuntu, please run `sudo apt install fwupdate-signed`.
* If you're running a different distribution, please file a bug with your distribution to get this resolved.