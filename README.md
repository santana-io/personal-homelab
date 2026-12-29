# Personal HomeLab (`Proxmox VE 9.3`)

A hands-on, documented HomeLab built from repurposed PC hardware to practice systems administration, virtualization, networking, and Identity & Access Management (IAM).

## Status

* **Current Stage:** Hypervisor Installed (**Proxmox VE `9.3-1`**)

## Planned Next Milestones

1. **Post-install cleanup:** Disable the paid Enterprise repository, enable the free `No-Subscription` repository, and run initial updates.
2. **Baseline hardening:** Configure key-based **SSH** access (`ed25519`, password authentication disabled).
3. **Project #1 — Media Server:** Deploy **Jellyfin** with RTX 2060 hardware transcoding and per-user family profiles.
4. **Project #2 — Identity & Systems Lab:** Build a local **Windows Server / Active Directory** environment (AD DS, DNS, OUs, GPOs, PowerShell automation).

## Hardware Baseline

| Component | Spec |
| :--- | :--- |
| **Motherboard** | Gigabyte X570 AORUS ELITE WIFI (Socket AM4) |
| **CPU** | AMD Ryzen 5 3600 (6C/12T, no integrated graphics) |
| **Cooler / Paste** | AMD stock cooler w/ Thermal Grizzly Duronaut |
| **RAM** | Corsair Vengeance LPX DDR4 (2 sticks, dual-channel `A2` / `B2`) |
| **Storage** | WD Blue 3D NAND SATA M.2 2280 1 TB SSD (`M2B`) |
| **GPU** | Gigabyte RTX 2060 OC 6 GB |
| **PSU** | MSI MAG A650GL (650W, fully modular) |
| **Case** | Corsair (3 case fans) |

## Hypervisor & Install Media

* **OS / Hypervisor:** Proxmox VE `9.3-1` (bare-metal Type 1)
* **ISO Verification:** SHA256 verified via PowerShell `Get-FileHash`
* **Boot Media:** Flashed to 8 GB USB in DD mode via Rufus `4.16.2445`

## Build & Troubleshooting Log

See the full chronological build table and issue log (`#001`–`#006`+) in [`docs/build-log.md`](docs/build-log.md).

## Security & Redaction Policy

No passwords, private keys, Wi-Fi SSIDs, serial numbers, or personal/home IP addresses are committed to this repository.
