## Tags
```
"Plugin": "wacom_usb"
"UpdateError": "device version not updated on success*"
```

## Summary
The Wacom plugin had a regression between 1.9.10 and 1.9.13 that meant the new version was not queried at the correct time -- although the update was actually completed successfully.

## Solution
1. Update to fwupd >= 1.9.15.
