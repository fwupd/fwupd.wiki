## Tags
```
"Plugin": "unifying"
"UpdateError": "failed to detach to bootloader"
```

## Summary
The newer signed Logitech Unifying devices took longer than the default 10 seconds to restart. Nordic signed receivers take 24s to reboot after a firmware upgrade and Texas signed receivers take 12s. The timeout has been increased to 30s in versions of fwupd >= 1.3.1.

## Solution
1. Run `fwupdmgr update` again to finish the update.
