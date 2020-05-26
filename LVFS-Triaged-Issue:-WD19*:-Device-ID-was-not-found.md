### Tags
```
"Plugin": "synaptics*"
"UpdateError": "device ID * was not found"

```
## Summary:
The exact device was missing when trying to perform the update.
A regression is present in fwupd 1.4.0 and fwupd 1.4.1 that prevents the WD19TB from completing the update if the Thunderbolt controller is out of date.

## Mitigation:
This particular issue is not yet fixed in the fwupd codebase as it's not easily reproducible to collect enough verbose logs.  Filing a bug with fwupd would be useful for the fwupd maintainers to fix the issue.

If possible don't unplug your dock or reboot your computer until you've collected the appropriate logs to file a bug.

1. Collect logs from the fwupd daemon in your current boot.
`journalctl -b -u fwupd.service`

2. Collect any command line output from `fwupdmgr` when you ran the update

3. Enable daemon verbose mode.
```
# fwupdmgr modify-config "VerboseDomains" "*"
```

4. Retry the update and repeat steps 1 and 2 if the issue happens again.

5. [File a bug](https://github.com/fwupd/fwupd/issues/new?assignees=&labels=bug&template=bug-report-general.md&title=)