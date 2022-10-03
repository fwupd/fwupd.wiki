# Summary

fwupd supports performing UEFI secure boot blocklist database (dbx) updates via the `uefi-dbx` plugin.  Unlike previous mechanisms that would apply dbx updates, fwupd will ensure that applying the update won't put the system into a potentially unbootable state for any installed operating system.

It does this by examining all binaries on the EFI system partition (ESP) against the authenticode checksums that are contained within the DBX update.  If one of the checksums is present, it will prevent the DBX update from being installed.

# Problems

```
Blocked executable in the ESP, ensure grub and shim are up to date: /boot/efi/EFI/BOOT/BOOTX64.EFI Authenticode checksum [af79b14064601bc0987d4747af1e914a228c05d622ceda03b7a4f67014fee767] is present in dbx
```
This means that the bootloader placed in the UEFI removable path has not been updated.

```
Blocked executable in the ESP, ensure grub and shim are up to date: /boot/efi/efi.factory/boot/bootx64.efi Authenticode checksum [2ea4cb6a1f1eb1d3dce82d54fde26ded243ba3e18de7c6d211902a594fe56788] is present in dbx
```
This is an [issue](https://bugs.launchpad.net/dell/+bug/1990179) with some systems shipped with Ubuntu from Dell.  A recovery partition is present on the system, but the bootloaders on the ESP haven't been updated.  Updating them would prevent the recovery partition from being bootable.

# General Solution
Even if this binary is unused, fwupd won't have any means to understand user intent.  So to continue applying the update, either update the binary to a newer version or remove the binary from the disk.