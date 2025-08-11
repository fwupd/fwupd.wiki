# Background
When installing a firmware update on a system that supports UEFI secure boot [shim](https://github.com/rhboot/shim) is used to boot the signed fwupd EFI application.  As part of running shim known secure boot vulnerabilities will be blocked.

If there is an existing bootloader on the machine that has such a vulnerability it's possible that installing a firmware update will prevent the machine from being able to boot with secure boot enabled.  To prevent this, fwupd will check existing binaries on the system.

# Message

When running fwupd a message like this will be shown if fwupd updates might cause the system to be unable to be bootable:

```sh
failed to write-firmware: shim sbatlevel for /snap/fwupd/7355/libexec/fwupd/efi/shimx64.efi.signed has a bricking update for entry shim (missing entry in current UEFI variable)
```

# Solution

Update all bootloaders on the machine to current versions.