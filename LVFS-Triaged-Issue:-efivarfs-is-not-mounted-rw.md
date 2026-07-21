### Tags
```
"Plugin": "uefi_kek"
"UpdateError": "*Error writing to file descriptor: Permission denied"

```
## Summary:
The update could not be written to the EFI variables. There are multiple possible causes:
* The efivarfs filesystem was not mounted with write permissions.
* The system firmware rejected the EFI variable update.

## Solution:
* If the efivarfs is mounted `ro`, change the permissions of efivarfs in `/etc/fstab` from `ro` to `rw` and retry the update.
* In the system firmware interface, reset secure boot keys to default (factory settings) then reboot and retry the update. If you have customized the secure boot keys, you may need to temporarily disable secure boot to apply the update then re-apply your customizations afterwards.
