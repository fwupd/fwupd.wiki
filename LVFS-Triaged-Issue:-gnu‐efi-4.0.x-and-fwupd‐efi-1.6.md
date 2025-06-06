### Tags
```
"Plugin": "uefi_capsule"
"RuntimeVersion(org.freedesktop.fwupd-efi)": "1.6"
```

## Summary:
If your distro has updated to gnu-efi 4.0.x then you *also* need to update fwupd-efi to 1.7 if you want firmware UEFI updates to actually work.

## Solution:
* Downgrade gnu-efi to < 4.0.x
* Upgrade fwupd-efi to >= 1.7

