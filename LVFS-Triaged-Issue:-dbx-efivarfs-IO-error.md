### Tags
```
"Plugin": "uefi_dbx"
"UpdateError": "failed to write data to efivarfs: Error writing to file descriptor*"

```
## Summary:
Some system firmware does not accept a new dbx update.

## Possible solutions

* Ensure Secure Boot is enabled in the BIOS, then try again.
* Reset your system's Secure Boot keys to default, then try again.
* Reset your system's Secure Boot policy to "Factory", then try again.
* Reset your system BIOS settings to defaults, then try again.
* Update your system BIOS to a newer version, or contact the OEM for further help.

## Other workarounds

If resetting the system firmware does not work, and there are no firmware updates available:

* Submit a pull request ([a good example](https://github.com/fwupd/fwupd/pull/8885)) to tell fwupd to ignore machines of this type. Use `sudo fwupdtool hwids` to find the CHIDs to use.
* Add `DisabledPlugins=uefi_dbx` to the `[fwupd]` section in `/etc/fwupd/fwupd.conf`.
* Turn off UEFI Secure Boot in your BIOS and try again.

## Individual user reports for specific systems

_See also: [fwupd/fwupd #9191](https://github.com/fwupd/fwupd/issues/9191)_

### Asus P8H67-I motherboard

Resetting the BIOS did not work for me. Unplugging the computer and pulling the CMOS battery backup also did not work. In my case, the fix was to clear the secure boot keys and then immediately reload the base keys.

### Lenovo [ThinkCentre M90n](https://pcsupport.lenovo.com/us/en/products/desktops-and-all-in-ones/thinkcentre-m-series-desktops/thinkcentre-m90n-1/11ad/11ad0027us/mj0cqbld)

One of the following things worked:

* resetting BIOS settings to default; _e.g._ <kbd>F11</kbd> on the main BIOS setup screen
* resetting all Secure Boot keys to default and Secure Boot policy to "Factory Policy" as described [here](https://pubs.lenovo.com/uefi_iot/secure_boot_config)
* (re)enabling Secure Boot