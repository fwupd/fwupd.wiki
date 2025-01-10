### Tags
```
"Plugin": "uefi_capsule"
"DistroId": "almalinux"

```
## Summary:
AlmaLinux 9.x does not work. There is a user uploading hundreds of (malicious?) reports that consist of update error text including text like "failed to delete xxx: Error removing file /xxx: No such file or directory" -- presumably trying to do an offline update with a UEFI capsule.

## Solution:
Stop doing this.