### Tags
```
"Plugin": "uefi_dbx"
"UpdateError": "*failed to parse raw data*"

```
## Summary:
A PE/COFF file in the ESP had an empty section, which fwupd cannot parse.

## Solution:
* Update fwupd to a version that includes https://github.com/fwupd/fwupd/pull/8409 -- i.e. >= 2.0.5 or >= 1.9.29
