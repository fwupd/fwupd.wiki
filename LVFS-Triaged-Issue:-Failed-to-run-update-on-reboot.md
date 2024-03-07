### Tags
```
"UpdateError": "failed to run update on reboot"

```
## Summary:
The update did not run on reboot.  This can be caused by a variety of reasons that will require some extra debugging.

## Solution:
1. Ensure "Boot Order Lock" is disabled in the system firmware setup.
2. Make sure to move boot entry "Linux firmware update" to boot position one.
3. Try turning off secure boot.  There is a known shim upstream bug in "recent" shim releases that causes it to not work with fwupd.  Attempts at fixing it:
* https://github.com/rhboot/shim/pull/374
* https://github.com/rhboot/shim/pull/379
* https://github.com/rhboot/shim/pull/381 

Ubuntu bug tracker:
https://bugs.launchpad.net/ubuntu/+source/shim/+bug/1929471
