### Tags
```
"Plugin": "uefi_capsule"
"UpdateError": "* does not have sufficient space*"

```
## Summary:
The EFI system partition does not have enough space to install the update.

## Solution:
* Delete log files or debug dumps from the ESP
* Reinstall your system and allocate at least 500MiB for the ESP partition
