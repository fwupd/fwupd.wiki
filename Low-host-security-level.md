# Introduction
The Host Security ID specification calls out specific firmware, platform and runtime configuration options be properly configured to attest to appropriate security.

To determine your host security ID and specific problems, update to fwupd 1.5.0 or later and run:

```
$ fwupdmgr security
```

## Low security level
A safe baseline for security should be **HSI:1**.  If your system isn't at least meeting this criteria, you should adjust firmware setup options, contact your manufacturer or replace the hardware.

### SPI BIOS region: Unlocked
The area of the flash chip containing the BIOS is not locked.  This means that an appropriately privileged adversary could write to it from within the OS.

### SPI lock: Disabled
The SPI chip is not locked, meaning that it can be written to by the OS.

### TPM: Not found
Your system does not contain a trusted platform module.  You should replace your hardware.

### TPM: Not in v2.0 mode
Your TPM is configured in TPM 1.2 and doesn't support the modern interfaces offered by newer TPMs.  If your TPM is configurable to run in TPM 2.0 mode, you should change it.  If it doesn't support changing this you should replace your hardware.

### UEFI dbx: Failed to parse update DBX
The local copy of UEFI revocation database is corrupted.  You should download an updated copy to replace it.

### UEFI dbx: Failed to parse EFI DBX
The UEFI revocation database is corrupted.  You should upgrade or reset your firmware to fix it.

### UEFI dbx: Hashes missing
The UEFI firmware revocation database is hashes that should be revoked.  Hashes that are revoked contain vulnerabilities that can be used to compromise the UEFI secure boot trust chain.  You should check with your distribution provider or BIOS provider for mitigations.

### UEFI Secure Boot: Disabled
UEFI Secure Boot ensures a trust chain stemming through the entire boot process until the kernel is loaded.  If secure boot is disabled an untrusted element can be loaded during bootup.  You should enable UEFI Secure Boot.