## Tags
```
"Plugin": "wacom_usb"
"UpdateError": "device version not updated on success*"
```

## Summary
The Wacom plugin had a regression starting on 1.9.11 that meant the new version was not queried at the correct time -- although the update was actually completed successfully.

## Solution
1. Update to fwupd >= 1.9.16.
