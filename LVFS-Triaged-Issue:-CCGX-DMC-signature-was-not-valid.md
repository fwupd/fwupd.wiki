### Tags
```
"Plugin": "ccgx_dmc"
"UpdateError": "constant FuStructCcgxDmcFwctInfo.signature was not valid, expected 0x54435746 and got 0xffffffff"

```
## Summary:
There was a fwupd regression that caused the firmware to be parsed in an invalid way.

## Solution:
Upgrade to fwupd >= 2.1.1 or fwupd >= 2.0.20.