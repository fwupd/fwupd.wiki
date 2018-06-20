# Tags
```
"Plugin" = "unifying"
"UpdateError" = "failed to run update_detach() on unifying: request timed out"
"FwupdVersion" < "1.0.9"
```

# Summary:
Some USB controllers take a long time to re-enumerate replugged devices.

# Solution:
This is fixed by fwupd versions >= 1.0.9, which increases the timeout for the device.

More details can be found in these references:

* https://github.com/hughsie/fwupd/commit/7039b4efe468c64a83761ee7aeece70ca0e86e00
