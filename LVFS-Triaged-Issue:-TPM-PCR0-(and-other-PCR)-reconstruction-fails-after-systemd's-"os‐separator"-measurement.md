## Symptom

`fwupdmgr security` / `fwupdtool security` reports:

```
✘ TPM PCR0 reconstruction: Invalid
```

while every other HSI check (Secure Boot, BootGuard, IOMMU, SPI locks, TPM presence, etc.) continues to pass. The system otherwise appears completely healthy, this is **not** a sign of firmware tampering, malware, or a broken TPM.

## Root cause

Starting with **systemd 261**, a new unit called `systemd-pcrosseparator.service` extends a fixed "os-separator" digest into a set of PCRs — **0, 1, 2, 3, 4, 5, 6, 7, 9, 12, 13, 14**, very early in boot (within the first ~1.2 seconds). This is intentional, upstream, documented behavior: see [[systemd's PCR measurement documentation](https://github.com/uapi-group/specifications/blob/main/specs/linux_tpm_pcr_registry.md)](https://github.com/uapi-group/specifications/blob/main/specs/linux_tpm_pcr_registry.md) and [`[systemd-pcrextend(8)](https://www.freedesktop.org/software/systemd/man/latest/systemd-pcrextend.html)`] https://www.freedesktop.org/software/systemd/man/latest/systemd-pcrextend.html).

The intent is to create a clean, deliberate boundary in the PCR chain between "measurements made by firmware" and "measurements made by the OS," partly as a countermeasure for firmware that doesn't correctly measure the TCG-mandated `EV_SEPARATOR` event itself.

**The problem for reconstruction tools:** fwupd (and `tpm2_eventlog`, and presumably any EDR/attestation tool doing the same thing) reconstructs the "expected" PCR0 value by replaying only the **firmware-authored TCG event log**, read from `/sys/kernel/security/tpm0/binary_bios_measurements`. The os-separator extension is a **userspace** measurement — it is never written to that firmware log at all. It's recorded separately, by systemd itself, in:

```
/run/log/systemd/tpm2-measure.log
```

...as a stream of [[JSON Text Sequences](https://www.rfc-editor.org/rfc/rfc7464)](https://www.rfc-editor.org/rfc/rfc7464) (readable with `jq --seq . /run/log/systemd/tpm2-measure.log`, or filtered with `jq -c 'select(.content.eventType=="os-separator")' /run/log/systemd/tpm2-measure.log`).

Since the firmware log ends where firmware/bootloader measurement ends, and the actual hardware PCR0 gets extended *again* afterward by systemd, the live TPM PCR0 and the firmware-log-only reconstruction permanently diverge, correctly, and by design. This isn't a bug in the firmware, the TPM, or (arguably) even in fwupd's current logic. It's that fwupd's reconstruction only had one authoritative source of truth (the firmware log) until systemd started legitimately extending PCRs outside of it.

### Why this can't be trivially "fixed" by just reading the systemd log

A TPM PCR extend is a one-way operation: `PCR_new = SHA256(PCR_old || digest)`. The TPM itself does not record *who* performed an extend or *why*, only the resulting digest. So there is no cryptographic way to prove, after the fact, that a specific userspace log entry is what actually caused a specific PCR change; a reconstruction tool that consults `tpm2-measure.log` would be trusting that log **optimistically**, the same way it already optimistically trusts the firmware TCG log (which is also unsigned and software-readable, just conventionally treated as authoritative). This isn't a reason not to do it, it's the same trust model reconstruction already relies on for the firmware log, but it's worth being explicit that "reconstruction" here means "replay what multiple software components *claim* they measured," not a cryptographically provable audit trail.

A tool wanting to correctly reconstruct post-systemd-261 PCR0 (or PCRs 1–7, 9, 12–14) would need to:

1. Replay the firmware TCG log as today, up through its end.
2. Additionally parse `/run/log/systemd/tpm2-measure.log` for entries matching the PCR being reconstructed, in timestamp order.
3. Continue the replay chain through those entries.
4. Compare the final result to the live PCR value.

Note this log is per-boot (lives under `/run`, not persisted) and is only present on systems where the relevant systemd measurement units actually ran.

## Why masking the service on the host often doesn't work

On systems using a **Unified Kernel Image (UKI)** with a systemd-based initrd (common on Arch via `mkinitcpio` + `ukify`, and on other distros via `dracut`), the os-separator measurement happens **inside the initrd**, before the real root filesystem is even mounted. The initrd runs its own independent systemd instance (its own PID 1), with its own embedded copy of `systemd-pcrosseparator.service`, baked into the UKI at build time. This can be confirmed with:

```
$ lsinitcpio -l /boot/EFI/Linux/<name>.efi | grep -E 'systemd-pcrosseparator|initrd-release' etc/initrd-release
usr/lib/systemd/system/sysinit.target.wants/systemd-pcrosseparator.service
usr/lib/systemd/system/systemd-pcrosseparator.service
usr/lib/systemd/systemd-pcrextend
```

(For dracut-based initrds, `lsinitrd` is the equivalent inspection tool.)

Because the initrd's systemd instance never mounts or reads the real root's `/etc/systemd/system/`, running `systemctl mask systemd-pcrosseparator.service` **on the host** has no effect on it — the host-side unit (and its mask) genuinely exist, but that copy of the service was never going to run again post-switch-root anyway; the os-separator extension is a one-time, initrd-stage event by design. You can confirm the host mask is inert but ineffective via:

```
$ systemctl cat systemd-pcrosseparator.service
# Unit systemd-pcrosseparator.service is masked.
$ sudo journalctl -b -u systemd-pcrosseparator.service -o short-monotonic --no-pager
[    1.152338] archlinux systemd-pcrextend[...]: Extended PCR index 0 with 'os-separator' ...
```
(hostname `archlinux`/similar generic default, not your real hostname, confirms this ran pre-switch-root, inside the initrd)

## Workaround (with an explicit caveat)

If you want your live system to stop diverging from firmware-log-only reconstruction, you can disable the measurement **at the initrd level** using the kernel command line parameter `rd.systemd.mask=`, which — unlike `systemd.mask=`, is parsed directly by the *initrd's* systemd instance at startup, before units run, and works regardless of host-side masks:

```
# Add to /etc/kernel/cmdline (mkinitcpio/ukify) or your bootloader's cmdline config:
rd.systemd.mask=systemd-pcrosseparator.service

# Then rebuild the UKI(s):
sudo mkinitcpio -P
# (or the equivalent for your initrd generator, e.g. dracut -f, then reboot)
```

After rebooting, confirm the unit didn't run and reconstruction is now valid:

```
$ sudo journalctl -b -u systemd-pcrosseparator.service --no-pager
-- No entries --
$ sudo fwupdmgr security
✔ TPM PCR0 reconstruction:       Valid
```

**This is a workaround, not a fix, and it has a real (if currently small) cost.** You are disabling a genuine hardening measurement, the clean firmware/OS boundary marker, not just silencing a false alarm. Consider whether it's right for you:

- If your firmware already correctly measures its own `EV_SEPARATOR` (check your firmware TCG log for `EV_SEPARATOR` events at the appropriate boundary), the specific problem this feature compensates for doesn't apply to you, and the practical value you're giving up is currently close to zero, very little tooling (e.g.`systemd-pcrlock`, which is still largely opt-in) currently depends on the os-separator boundary existing.
- It's fully reversible: remove the `rd.systemd.mask=` parameter, rebuild, reboot.
- It is **not** recommended as a blanket "fix" for this HSI failure if you rely on any policy (sealed secrets, attestation, `systemd-pcrlock`) that might come to depend on this boundary in the future.

## Timing note

The os-separator mechanism was introduced in systemd 261 itself, not in a later point release. However, several users (including the reporter of this issue) only observed `TPM PCR0 reconstruction: Invalid` starting after updating to systemd **261.3-1**, having run 261-1/261.1-1/261.2-1 for weeks without the symptom. This is consistent with something in 261.3 changing whether/how the relevant unit is enabled by default, rather than the measurement itself being newly introduced, but this hasn't been root-caused against systemd's own changelog yet. If you can identify the specific change, please update this page or comment on [[fwupd#11004](https://github.com/fwupd/fwupd/issues/11004)](https://github.com/fwupd/fwupd/issues/11004).

## Related

- fwupd issue: https://github.com/fwupd/fwupd/issues/11004
- Original discussion thread: https://mastodon.social/@hughsie/117285434439008919
- `systemd-pcrextend(8)`: https://www.freedesktop.org/software/systemd/man/latest/systemd-pcrextend.html
- UAPI group PCR registry spec: https://github.com/uapi-group/specifications/blob/main/specs/linux_tpm_pcr_registry.md