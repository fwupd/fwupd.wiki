### Tags
```
"UpdateError": "device version not updated on success"

```
## Summary:
fwupd 1.2.5 has a bug where we fail to use the new device coming out of replug to check the new version number. Although the update succeeded, a failure is logged.

## Solution:
Update fwupd to 1.2.6 or ignore the false positive.