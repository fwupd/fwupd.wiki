### Tags
```
"Plugin": "uefi_kek"
"UpdateError": "*Error writing to file descriptor: Permission denied"

```
## Summary:
The efivarfs filesystem was not mounted with write permissions.

## Solution:
* Change the permissions of efivarfs in `/etc/fstab' from `ro` to `rw` and retry the update.
