### Tags
```
"Plugin": "uefi_dbx"
"UpdateError": "Blocked executable in the ESP"

```
## Summary:
There is a blocked executable in the ESP, which needs to be updated before the dbx update can be deployed.

## Solution:
This is an expected failure. Newer fwupd versions do not consider this a failure worthy of uploading a report for.