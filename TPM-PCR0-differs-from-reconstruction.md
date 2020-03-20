# Summary
Starting with fwupd 1.3.8, the daemon will attempt to reconstruct the TPM PCR0 value using the firmware's TPM event log.  If the calculation leads to a different value than stored in the PCR it means one of four things:

1. An error in the firmware TPM event log.
2. An error in the fwupd reconstruction of the TPM PCR0
3. A hardware failure
4. Presence of malware on the system

## Analysis

In order to conclude what type of failure this is, fwupd has the ability to demonstrate the construction of PCR0 using TPM event log in a tool called `fwupdtpmevelog`.

Please file a bug report to https://github.com/fwupd/fwupd and include the output of this tool when run as root:

### Packaged install
Fwupd 1.3.8
```
# /usr/libexec/fwupd/fwupdtpmevlog
```

Fwupd 1.3.9 or later
```
# /usr/bin/fwupdtpmevlog
```

### Snap install
```
# fwupd.fwupdtpmevlog
```