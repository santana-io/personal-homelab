# Personal HomeLab (`Proxmox VE 9.3`)

A hands-on, documented HomeLab built from repurposed PC hardware to practice systems administration, virtualization, networking, and Identity & Access Management (IAM).

## Hardware Baseline
| Component | Spec |
| :--- | :--- |
| **Motherboard** | Gigabyte X570 AORUS ELITE WIFI (Socket AM4) |
| **CPU** | AMD Ryzen 5 3600 (6C/12T, no integrated graphics) |
| **Cooler / Paste** | AMD stock cooler w/ Thermal Grizzly Duronaut |
| **RAM** | Corsair Vengeance LPX DDR4 (2 sticks, dual-channel `A2`/`B2`) |
| **Storage** | WD Blue 3D NAND SATA M.2 2280 1 TB SSD (`M2B`) |
| **GPU** | Gigabyte RTX 2060 OC 6 GB |
| **PSU** | MSI MAG A650GL (650W, fully modular) |
| **Case** | Corsair (3 case fans) |

## Hypervisor & Install Media
* **OS / Hypervisor:** Proxmox VE `9.3-1` (bare-metal Type 1)
* **ISO Verification:** SHA256 verified via PowerShell `Get-FileHash`
* **Boot Media:** Flashed to 8 GB USB in DD mode via Rufus `4.16.2445`

## Build & Troubleshooting Log
* **#001 — No Power on First Press:** 10-pin PSU-side split of the modular 24-pin ATX cable was unplugged under adjacent cabling. Seated flush; verified resolved.
* **#002 — No Video Output:** HDMI plugged into motherboard I/O on a CPU without integrated graphics. Moved HDMI to the RTX 2060; verified resolved.
* **#003 — Unrecognized USB Filesystem in Windows:** Windows showed two unreadable partitions (`D:`/`E:`) after DD-mode flashing. Confirmed as expected Linux partition behavior.

## Security & Redaction Policy
No passwords, private keys, Wi-Fi SSIDs, serial numbers, or personal/home IP addresses are committed to this repository.
