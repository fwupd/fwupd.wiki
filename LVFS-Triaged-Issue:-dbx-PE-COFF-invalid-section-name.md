### Tags
```
"Plugin": "uefi_dbx"
"UpdateError": "*Blocked executable in the ESP*invalid section name*"

```
## Summary:
A PE/COFF file in the ESP was not valid, and does not have a PE/COFF section name.

## Solution:
* update fwupd to a version that includes https://github.com/fwupd/fwupd/pull/8419 -- i.e. >= 2.0.5 or >= 1.9.29

## See also
* https://github.com/veracrypt/VeraCrypt/issues/1480
