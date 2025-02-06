### Tags
```
"Plugin": "uefi_dbx"
"UpdateError": "*Error opening file*: Is a directory*"

```
## Summary:
Some system firmware adds garbage to the EFI LoadOption entry in violation of spec recommendations.
This extra data is tagged with bytes in the "data" portion to imply some form of ownership, instead of actually putting something in the spec to represent that meaningfully.

We do not know why some vendors do this, but it seems to be mostly ASUS and Toshiba machines affected.

## Solution:
* Update fwupd to a version that includes [the fix to ignore the garbage data](https://github.com/fwupd/fwupd/pull/8436) -- i.e. >= 2.0.6 or >= 1.9.29
