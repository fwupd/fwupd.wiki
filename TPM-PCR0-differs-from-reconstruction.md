# Summary
Starting with fwupd 1.3.8, the daemon will attempt to reconstruct the TPM PCR0 value using the firmware's TPM event log.  If the calculation leads to a different value than stored in the PCR it means one of five things:

1. An error in the firmware TPM event log.
2. An error in the fwupd reconstruction of the TPM PCR0
3. A hardware failure
4. Presence of malware on the system
5. TPM PCR are not measured by the boot loader
    - Measured boot: GRUB, systemd-boot, UKI that uses systemd-stub as UEFI stub
    - Not measured: Limine, reFind 

## Known bugs
Several known bugs [#1](https://github.com/fwupd/fwupd/pull/2183), [#2](https://github.com/fwupd/fwupd/pull/2394) were found with the TPM reconstruction.
These bugs are fixed in:
* 1.5.x and later series in `1.5.0`
* 1.4.x series in `1.4.7`
* 1.3.x series in `1.3.12`

If you are having problems and are running an earlier version than this, **please update to a newer version before reporting an issue.**

## Analysis

In order to conclude what type of failure this is, fwupd has the ability to demonstrate the construction of PCR0 using TPM event log in a tool called `fwupdtpmevlog`.

Please file a bug report to https://github.com/fwupd/fwupd and include the output of this tool when run as root:

### Packaged install
Fwupd 1.3.x: Please be sure you are running fwupd 1.3.11 or later.
Fwupd 1.4.x: Please be sure you are running fwupd 1.4.5 or later.
```
# /usr/bin/fwupdtpmevlog
```

### Snap install
Please ensure you have a snap from fwupd 1.5.0 or later.
```
# fwupd.fwupdtpmevlog
```