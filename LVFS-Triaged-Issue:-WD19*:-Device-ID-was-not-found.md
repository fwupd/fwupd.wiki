### Tags
```
"Plugin": "synaptics*"
"UpdateError": "device ID * was not found"

```
## Summary:
The exact device was missing when trying to perform the update.  When this issue occurs a device within the dock is operating in an unintended state.

## Mitigation:
This particular issue is not yet fixed in the fwupd codebase as it's not easily reproducible to collect enough verbose logs.  Filing a bug with fwupd would be useful for the fwupd maintainers to fix the issue.

If possible don't unplug your dock, any peripherals attached to the dock or reboot your computer until you've collected the appropriate logs to file a bug.

[File a bug](https://github.com/fwupd/fwupd/issues/new?assignees=&labels=bug&template=bug-report-wd19.md&title=)

