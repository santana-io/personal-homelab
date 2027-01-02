# Personal HomeLab (`Proxmox VE 9.3`)

A hands-on, documented HomeLab built from repurposed PC hardware to practice systems administration, virtualization, networking, and Identity & Access Management (IAM).

## Status

- **Current Stage:** Baseline Hardened & Online (**Proxmox VE `9.3-1`**, `pve-no-subscription` repo configured, key-only SSH, non-root `sudo` admin enabled, direct `root` SSH disabled)

## Completed Milestones

- [x] **Hardware Assembly & OS Install:** Built bare-metal server, verified Proxmox VE `9.3-1` ISO (SHA256), installed on WD Blue 1 TB M.2 SSD, and switched to the `pve-no-subscription` repository.
- [x] **SSH Key-Only Hardening:** Deployed Ed25519 key authentication, disabled password logins via `/etc/ssh/sshd_config.d/00-homelab-hardening.conf`, and configured a local `ssh homelab` alias.
- [x] **Least-Privilege Admin Setup:** Created a dedicated non-root `sudo` account (`paul`), verified privilege escalation, and disabled direct `root` SSH logins (`PermitRootLogin no`).

## Planned Next Milestones

1. **Multi-User IAM Sandbox:** Create a separate non-root SSH account and isolated Proxmox Web UI Resource Pool (`PVEVMAdmin`) for family computer engineering labs.
2. **Project #1 — Media Server:** Deploy **Jellyfin** with RTX 2060 hardware transcoding and per-user family profiles.
3. **Project #2 — Identity & Systems Lab:** Build a local **Windows Server / Active Directory** environment (AD DS, DNS, OUs, GPOs, PowerShell automation).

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

- **OS / Hypervisor:** Proxmox VE `9.3-1` (bare-metal Type 1)
- **ISO Verification:** SHA256 verified via PowerShell `Get-FileHash`
- **Boot Media:** Flashed to 8 GB USB in DD mode via Rufus `4.16.2445`

## Build & Troubleshooting Log

See the full chronological build table, sanitized hardware photos, security hardening steps, and issue log (`#001`–`#009+`) in [`docs/build-log.md`](docs/build-log.md).

## Security & Redaction Policy

No passwords, passphrases, private keys, Wi-Fi SSIDs, serial numbers, or public IP addresses are committed to this repository. Any IP addresses shown in documentation are private, non-routable LAN addresses (RFC 1918).
