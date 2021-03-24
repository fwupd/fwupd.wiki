# Tags
```
"Plugin" = "logitech_hidpp"
"UpdateError" = "did not come back"
```

# Summary:
Unifying devices with signed firmware take a long time to re-enumerate.

# Solution:
This is fixed by fwupd versions >= 1.5.8, which increases the timeout for the device. On older versions you can remove the device and plug it back in to complete the update.
