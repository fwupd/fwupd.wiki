# Background

When fwupd is compiled with UEFI support (`plugin_uefi=true`) during startup `fwupd` checks to see if the UEFI runtime is available.
If the plugin startup fails, a message is shown with a link to this page.


This warning can be ignored if UEFI firmware updates are not desired. It can be disabled by adding

```
DisabledPlugins=test;invalid;bios
```
to `/etc/fwupd/fwupd.conf` or `/etc/fwupd/daemon.conf` (depending on fwupd version) or by recompiling without UEFI support.

