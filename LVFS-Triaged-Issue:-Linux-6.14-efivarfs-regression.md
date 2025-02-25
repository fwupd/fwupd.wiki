### Tags
```
"Plugin": "uefi_capsule"
"KernelVersion" > "6.12.0"
"UpdateError": "*failed to set * as mutable*"

```
## Summary:
The Linux kernel regressed beween 6.12 to 6.13, changing the userspace efivarfs interface: https://github.com/torvalds/linux/commit/908af31f4896f2c0645031f8b74a89d3a8beb5b9

## Solution:
Downgrade back to kernel 6.12 to perform the update, or update to fwupd that has been patched with https://github.com/fwupd/fwupd/pull/8500, i.e. >= 2.0.7 or >= 1.9.29
