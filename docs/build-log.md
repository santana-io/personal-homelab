# Build & Troubleshooting Log

| # | Date | Step | Status | Notes |
| :- | :--- | :--- | :--- | :--- |
| 01–07 | 2026-12-28 | Parts staging, assembly & wiring | Confirmed | Hardware assembled in Corsair case (3 fans) |
| 08 | 2026-12-28 | First power-on & POST | Confirmed | Resolved Issue #001 & #002; booted to existing OS |
| 09 | 2026-12-28 | Existing data review & backup | Confirmed | Old files backed up to separate USB and set aside |
| 10 | 2026-12-28 | BIOS/UEFI baseline check | Pending | Waiting on #11 drive wipe |
| 11 | 2026-12-28 | Drive wipe (WD Blue 1 TB SSD) | In progress | Windows 10 Reset with **Clean data** enabled |
| 12 | 2026-12-28 | Hypervisor selection | Confirmed | Proxmox VE `9.3-1` (bare-metal Type 1) |
| 13 | 2026-12-28 | Installer USB creation | Confirmed | SHA256 verified; flashed in DD mode via Rufus `4.16.2445` |
| 14 | 2026-12-28 | GitHub repo initialization | Confirmed | `santana-io/personal-homelab` with `README.md` and `.gitignore` |

## Troubleshooting Issues

### Issue #001 — No Power on First Press
* **Status:** Resolved
* **Root Cause:** The 10-pin PSU-side split of the modular 24-pin ATX cable was unplugged and hidden under adjacent cables in low lighting.
* **Fix:** Seated the 10-pin plug flush into the MSI MAG A650GL; power restored.

### Issue #002 — No Video Output on Boot
* **Status:** Resolved
* **Root Cause:** HDMI cable was plugged into the motherboard I/O on a Ryzen 5 3600 (no integrated graphics).
* **Fix:** Moved HDMI to the Gigabyte RTX 2060 OC 6 GB; display restored.

### Issue #003 — Unrecognized USB Filesystem in Windows
* **Status:** Expected Behavior
* **Observation:** Windows displayed two unreadable partitions (`D:` and `E:`) after DD-mode flashing.
* **Explanation:** Proxmox uses Linux filesystems that Windows cannot natively read. Do not format the drive.
