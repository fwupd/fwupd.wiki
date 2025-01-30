### Tags
```
"Plugin": "uefi_dbx"
"UpdateError": "*Blocked executable in the ESP*invalid section name*"

```
## Summary:
A PE/COFF file in the ESP was not valid, and does not have a PE/COFF section name.

## Solution:
* Update VeraCrypt to a version that has fixed https://github.com/veracrypt/VeraCrypt/issues/1480
