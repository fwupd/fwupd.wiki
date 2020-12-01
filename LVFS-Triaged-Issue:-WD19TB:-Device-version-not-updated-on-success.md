### Tags
```
"Plugin": "thunderbolt"
"RuntimeVersion(org.freedesktop.fwupd)" < "1.5.3"
"RuntimeVersion(org.kernel)" > "5.7"
"UpdateError": "device version not updated on success"

```
## Summary:
The Dell WD19TB will use a delayed activation flow on newer kernel versions.  In this flow the new firmware won't apply until the device has been unplugged.  It's expected that reading the firmware version will be the same.

## Solution:
Update fwupd to 1.5.3 which [includes the fix](https://github.com/fwupd/fwupd/pull/2631) or ignore the false positive.