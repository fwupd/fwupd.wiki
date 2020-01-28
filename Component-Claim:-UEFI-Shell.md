# UEFI Shell

Including the Shell.efi in a firmware update can create additional supply chain security risks. From the UEFI shell it is very easy to downgrade processor microcode or to abuse the existing update process. It also makes attacking SMI handlers much easier, e.g. [ThinkPwn](https://github.com/Cr4sh/ThinkPwn).

The EFI shell allows direct RW access to memory using `mm` command, which by itself defeats SecureBoot and everything else that's security is based on memory not being being attacker-controlled.