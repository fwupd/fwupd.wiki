# OUI Quirk Required

Hello! You're looking at this page because you noticed some output in the `fwupd` or `fwupdtool` log.

You can now ignore this request since [a workaround](https://github.com/fwupd/fwupd/pull/2716) has been merged.

If you need to fix this to remove the warning, the first thing to do is to check https://github.com/fwupd/fwupd/blob/master/plugins/ata/ata.quirk to see if your oui quirk has been reported and fixed already. You might be running a very old version of fwupd, and there's no need to report an issue if we've fixed it already in a later version.

## Unknown Values

If your report contains the values `FIXME`, like this:

    [DeviceInstanceId=OUI\123456]
    Vendor = FIXME
    VendorId = ATA:UNKNOWN

You will need to find the correct Vendor value (e.g. finding `Samsung` by searching for `123456`) from http://standards-oui.ieee.org/oui.txt and if your report contains the value `UNKNOWN` please also find the correct value of VendorId (e.g. `ATA:0x144D` by searching for `Samsung`) from https://pci-ids.ucw.cz/v2.2/pci.ids

## Known Values

    [DeviceInstanceId=OUI\123456]
    Vendor = Samsung
    VendorId = ATA:144d

This is ready to go!

# Fixing the problem

If you know how, please submit a pull request with the oui quirk added in the right place in `plugins/ata/ata.quirk` -- the file should be roughly ordered according to the OUI ID value. If this sounds too complicated, please just open an issue here https://github.com/fwupd/fwupd/issues and paste everthing between the `---` marks. 

Thanks for making fwupd better!