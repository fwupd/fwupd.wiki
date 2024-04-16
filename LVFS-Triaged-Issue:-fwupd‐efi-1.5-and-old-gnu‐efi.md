### Tags
```
"Plugin": "uefi_capsule"
"RuntimeVersion(org.freedesktop.fwupd-efi)": "1.5"

```
## Summary:
When fwupd 1.5 has been built with an old gnu-efi version the update may not be started properly.

## Solution:
Upgrade to fwupd-efi 1.6 which has a build-time requirement of gnu-efi >= 3.0.18.