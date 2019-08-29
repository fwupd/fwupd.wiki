### Tags
```
"Plugin": "uefi"
"UpdateError": "*No space left on device"

```
## Summary:
The EFI System Partition does not have enough unused space to hold the firmware file, 
or the number of EFI variables in efivarfs exceeded the limit.

## Solution:
Either delete un-needed files from the ESP or recreate it on a bigger partition,
and remove Unncessery variables (such as dump-*) from efivarfs.
