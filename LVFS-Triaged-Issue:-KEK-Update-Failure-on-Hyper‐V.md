### Tags
```
"Plugin": "uefi_kek"
"UpdateError": "failed to write-firmware*"
"Guid": "814e950f-1449-566a-a190-42c9d3a3a2df"
"AppStreamId": "com.microsoft.kek.microsoft.2f4224e0.firmware"

```
## Summary:
On some Hyper‑V virtual machines, updating the Secure Boot Key Exchange Key (KEK) wil fail until the HCL version is updated.
Unfortunately there is no way to know ahead of time if the update will succeed as the HCL version is not exported to the client, and the host UEFI firmware firmware is listed as v4.1 for both broken and fixed firmware versions.

## Solution:
This issue is addressed in Windows updates released on and after April 14, 2026. To resolve the deployment you [must deploy updates to the host](https://support.microsoft.com/en-us/topic/known-issues-and-resolutions-for-secure-boot-certificates-updates-5813673d-2577-4718-ad28-2554a9178e40#bkmk_certificate_updates_fail_with_event_id_1795), not the guest -- then KEK Linux guest updates will complete successfully.
