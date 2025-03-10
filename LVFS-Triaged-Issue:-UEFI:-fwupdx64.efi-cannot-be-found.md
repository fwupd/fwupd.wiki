### Tags
```
"Plugin": "uefi_capsule"
"UpdateError": "/usr/libexec/fwupd/efi/fwupdx64.efi cannot be found"

```
## Summary:
The fwupd installation is incomplete.

## Solution:
Ensure fwupd-efi is actually installed.

## Solution 2:
Reinstall `fwupd` and make sure `fwupd-signed` is installed:

```bash
sudo apt purge fwupd -y
sudo apt install fwupd fwupd-signed -y
```