### Tags
```
"Plugin": "uefi_capsule"
"DistroId": "almalinux"
"DistroVersion": "9.4"
"Flags": "138013573417"

```
## Summary:
AlmaLinux 9.4 does not work. There is a user uploading dozens of (malicious?) reports that consist of update error text including text like "failed to delete xxx: Error removing file /xxx: No such file or directory" -- presubably trying to do an offline update with a UEFI capsule.

## Solution:
Stop doing this.