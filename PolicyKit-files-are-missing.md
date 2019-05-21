# Summary
[PolicyKit](https://www.freedesktop.org/software/polkit/docs/latest/) is used to authorize requests from a client such as `fwupdmgr` to the daemon, `fwupd`.  It allows running the client as a user session.

# PolicyKit files are missing
This error will come up when PolicyKit files are not installed into the proper location for the daemon to use.
The two important files are:
```
$PREFIX/share/polkit-1/actions/org.freedesktop.fwupd.policy
$PREFIX/share/polkit-1/rules.d/org.freedesktop.fwupd.rules
```

# Causes
This happens notably from two situations:
## Hand install
A "hand" install that the files were not manually copied over.
* By default fwupd will install into the `PREFIX` `/usr/local`.
* PolicyKit by default doesn't look in the `$PREFIX` `/usr/local` for policies.

## Snap/Deb interactions
When both the snap and deb are installed if the deb is removed, it will remove these files that are shared with the snap.

# Resolution
* If using a package such as the snap, reinstall the package.
* If using a hand install, manually copy the files to your correct `$PREFIX` that PolicyKit looks for.
