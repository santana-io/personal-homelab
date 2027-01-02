# Build & Troubleshooting Log

| # | Date | Step | Status | Notes |
| :- | :--- | :--- | :--- | :--- |
| 01–07 | 2026-12-28 | Parts staging, assembly & wiring | Confirmed | Hardware assembled in Corsair case (3 fans) — [see photos](#hardware-build-photos) |
| 08 | 2026-12-28 | First power-on & POST | Confirmed | Resolved Issue #001 & #002; booted to existing OS |
| 09 | 2026-12-28 | Existing data review & backup | Confirmed | Old files backed up to separate USB and set aside |
| 10 | 2026-12-28 | BIOS/UEFI baseline check | Confirmed | Booted Gigabyte `F12` boot menu; launched Proxmox USB via **Partition 2** (EFI) |
| 11 | 2026-12-28 | Drive wipe (WD Blue 1 TB SSD) | Confirmed | Windows 10 Reset finished to Setup; bypassed for Proxmox VE install |
| 12 | 2026-12-28 | Hypervisor selection | Confirmed | Proxmox VE `9.3-1` (bare-metal Type 1) |
| 13 | 2026-12-28 | Installer USB creation | Confirmed | SHA256 verified; flashed in DD mode via Rufus `4.16.2445` |
| 14 | 2026-12-28 | GitHub repo initialization | Confirmed | `santana-io/personal-homelab` with `README.md` and `.gitignore` |
| 15 | 2026-12-28 | Proxmox VE 9.3-1 installation | Confirmed | Installed to WD Blue 1 TB M.2 SATA SSD (`ext4`) with wired Ethernet connected |
| 16 | 2026-12-28 | Relocation & Web UI check | Confirmed | Safe shutdown (`shutdown -h now`), moved to Quantum Fiber LAN, verified Web UI at `https://192.168.1.22:8006/` |
| 17 | 2026-12-28 | Repo switch, initial upgrade & reboot | Confirmed | Disabled Enterprise repos (`pve-enterprise`, `ceph`), enabled `pve-no-subscription`, ran `apt-get update` (`TASK OK`), upgraded 28 packages, rebooted `pve` and verified ~2 min uptime |
| 18 | 2026-12-29 | Hardware build photos uploaded | Confirmed | Sanitized serial/barcode stickers, uploaded renamed photos to `images/`, and embedded them in `docs/build-log.md` |
| 19 | 2026-12-29 | SSH key-only hardening & client alias | Confirmed | Ed25519 key auth enabled, password login disabled via `00-homelab-hardening.conf`, `ssh homelab` alias verified — [details](#ssh-key-only-hardening-2026-12-29) |
| 20 | 2027-01-01 | Non-root `sudo` user & root SSH disabled | Confirmed | Created non-root user `paul` with `sudo`, copied Ed25519 key, set `PermitRootLogin no`, updated `ssh homelab` alias — [details](#non-root-admin-user--disabled-root-ssh-2027-01-01) |
| 21 | 2027-01-01 | NVIDIA host driver & LXC GPU passthrough | Confirmed | Installed NVIDIA `620.85.02` w/ DKMS on host, configured `nvidia_uvm` + `udev` persistence, created unprivileged Debian 13 LXC (`CT 100`) w/ `--dev0`–`--dev5` (`mode=0666`) — [details](#jellyfin-media-server--rtx-2060-gpu-passthrough-2027-01-01) |
| 22 | 2027-01-01 | Jellyfin deployment & NVENC verification | Confirmed | Installed Jellyfin via official Debian 13 APT repo (`http://192.168.1.38:8096`), created `/srv/media/{movies,shows,music,books}`, configured family profiles, verified `h264_nvenc` at `5.42x` speed — [details](#jellyfin-media-server--rtx-2060-gpu-passthrough-2027-01-01) |

## Troubleshooting Issues

### Issue #001 — No Power on First Press
- **Status:** Resolved
- **Root Cause:** The 10-pin PSU-side split of the modular 24-pin ATX cable was unplugged and hidden under adjacent cables in low lighting.
- **Fix:** Seated the 10-pin plug flush into the MSI MAG A650GL; power restored.

### Issue #002 — No Video Output on Boot
- **Status:** Resolved
- **Root Cause:** HDMI cable was plugged into the motherboard I/O on a Ryzen 5 3600 (no integrated graphics).
- **Fix:** Moved HDMI to the Gigabyte RTX 2060 OC 6 GB; display restored.

### Issue #003 — Unrecognized USB Filesystem in Windows
- **Status:** Expected Behavior
- **Observation:** Windows displayed two unreadable partitions (`D:` and `E:`) after DD-mode flashing.
- **Explanation:** Proxmox uses Linux filesystems that Windows cannot natively read. Do not format the drive.

### Issue #004 — Windows 10 Reset Blank Screen / Perceived Stall
- **Status:** Resolved
- **Root Cause:** Display stayed dark during the background "Clean data" overwrite and reboot handoff.
- **Fix:** Allowed the transition to finish; Windows Setup eventually loaded, confirming the wipe completed, then bypassed it to install Proxmox VE 9.3-1.

### Issue #005 — PC Booted to Windows Instead of USB
- **Status:** Resolved
- **Root Cause:** Windows Boot Manager had priority over the USB installer in BIOS/UEFI.
- **Fix:** Used the one-time Gigabyte `F12` Boot Menu and selected **Partition 2** (the UEFI EFI partition created by DD-mode flashing).

### Issue #006 — Missing Network Link in Proxmox Installer
- **Status:** Resolved
- **Root Cause:** Ethernet cable had not yet been connected to the rear LAN port during the initial installer run.
- **Fix:** Connected wired Ethernet to the motherboard LAN port and restarted the installer so network settings configured cleanly.

### Issue #007 — `Update package database` Error on Fresh Install
- **Status:** Resolved
- **Root Cause:** Paid Enterprise repositories (`pve-enterprise.sources` and `ceph.sources`) are enabled by default without a subscription key.
- **Fix:** Disabled both Enterprise repos, added the free `pve-no-subscription` repository, refreshed the package database (`TASK OK`), and completed the initial upgrade and reboot.

### Issue #008 — SSH Command Failed When Including Web UI Port (`:8006`)
- **Status:** Resolved
- **Root Cause:** Appended `:8006` (the Proxmox Web UI port) to the SSH destination address (`paul@192.168.1.22:8006`), causing hostname resolution to fail.
- **Fix:** Removed `:8006` so SSH connected over default port `22`.

### Issue #009 — Root Block Test Run Inside Remote Shell
- **Status:** Resolved
- **Root Cause:** Executed the `ssh -i ~/.ssh/id_ed25519_homelab root@192.168.1.22` verification command while still logged into `paul@pve:~$` instead of the Windows workstation, where the private key lives.
- **Fix:** Cancelled the prompt, switched to a local Windows PowerShell window, and re-ran the test to confirm `Permission denied (publickey)`.

### Issue #010 — `dkms: command not found` as Non-Root User
- **Status:** Resolved
- **Root Cause:** `/usr/sbin` is not included in a standard non-root user's `$PATH` on Debian, preventing `dkms status` from resolving without elevation.
- **Fix:** Ran `sudo dkms status`, confirming `nvidia/620.85.02, 7.0.14-37-pve, x86_64: installed`.

### Issue #011 — Restricted LXC GPU Device Permissions (`0660`)
- **Status:** Resolved
- **Root Cause:** Proxmox `--dev[n]` device passthrough defaults to `crw-rw----` (`root:root`) inside the container, which blocks the non-root `jellyfin` service account from accessing NVENC/CUDA.
- **Fix:** Stopped `CT 100`, updated `--dev0` through `--dev5` with `,mode=0666`, restarted the container, and verified `crw-rw-rw-` permissions plus non-root GPU access via `su -s /bin/bash jellyfin -c "nvidia-smi -L"`.

## Hardware Build Photos

**01 — Staged parts & Corsair case**
![Staged homelab parts and Corsair case](../images/01-staged-parts-and-case.jpg)

**02 — Empty Corsair chassis & intake fans**
![Empty Corsair case showing three intake fans](../images/02-corsair-case-empty-chassis.jpg)

**03 — Motherboard unboxing (Gigabyte X570 AORUS ELITE WIFI)**
![Gigabyte X570 AORUS ELITE WIFI motherboard in anti-static bag](../images/03-x570-aorus-elite-wifi-unboxing.jpg)

**04 — CPU seated in AM4 socket (AMD Ryzen 5 3600)**
![AMD Ryzen 5 3600 seated in AM4 socket](../images/04-ryzen-5-3600-cpu-socket.jpg)

**05 — CPU & WD Blue M.2 SSD installed (sanitized)**
![X570 motherboard with Ryzen 5 3600 and WD Blue M.2 SSD installed](../images/05-x570-cpu-m2-ssd-installed.jpg)

**05b — WD Blue 1 TB SATA M.2 SSD close-up (sanitized)**
![Close-up of WD Blue 1 TB SATA M.2 SSD](../images/05b-wd-blue-1tb-m2-ssd-closeup.jpg)

**06 — DDR4 RAM (Corsair Vengeance LPX)**
![Corsair Vengeance LPX DDR4 RAM sticks](../images/06-corsair-vengeance-lpx-ddr4-ram.jpg)

**07 — GPU staged (Gigabyte RTX 2060 OC 6 GB)**
![Gigabyte RTX 2060 OC 6 GB in anti-static bag](../images/07-gigabyte-rtx-2060-oc-6gb-labeled.jpg)

**08 — Aligning motherboard inside case**
![Aligning X570 motherboard inside Corsair case](../images/08-motherboard-case-alignment.jpg)

**09 — Securing motherboard to standoffs**
![Securing motherboard to case standoffs](../images/09-motherboard-standoff-screw-install.jpg)

**10 — Final fastening with AMD stock cooler & M.2 visible**
![Final fastening with AMD stock cooler and M.2 SSD installed](../images/10-cooler-and-board-final-fastening.jpg)

## Security Hardening

### SSH Key-Only Hardening (2026-12-29)

- **Client key generation:** Generated an Ed25519 key pair on the Windows workstation (`~/.ssh/id_ed25519_homelab`); stored the key passphrase separately from the Proxmox `root` password in Bitwarden.
- **Authorized keys deployment:** Appended the `.pub` public key to `/etc/pve/priv/authorized_keys` (Proxmox's cluster-synced root key file), leaving the existing internal `ssh-rsa` entry intact. Verified key-only login using `-o PreferredAuthentications=publickey`.
- **Config backup & precedence check:** Backed up `/etc/ssh/sshd_config` to `/etc/ssh/sshd_config.bak` and confirmed `Include /etc/ssh/sshd_config.d/*.conf` (line 12) loads ahead of `PermitRootLogin yes` (line 33) and `KbdInteractiveAuthentication no` (line 64).
- **Hardening drop-in:** Created `/etc/ssh/sshd_config.d/00-homelab-hardening.conf`:
  - `PermitRootLogin prohibit-password` (`sshd -T` displays the synonym `without-password`)
  - `PasswordAuthentication no`
  - `KbdInteractiveAuthentication no`
  - `PubkeyAuthentication yes`
- **Validation & reload:** Confirmed clean syntax with `sshd -t`, verified effective settings with `sshd -T`, and ran `systemctl reload ssh` while keeping an active fallback session open.
- **Post-reload verification:**
  - `ssh -o PubkeyAuthentication=no root@192.168.1.22` rejected immediately with `Permission denied (publickey)` and no password prompt.
  - `ssh -i ~/.ssh/id_ed25519_homelab -o PreferredAuthentications=publickey root@192.168.1.22` succeeded and opened `root@pve:~#`.
- **Client note:** Proxmox `root` password remains active for Web UI (`:8006`) and physical console access only.

### Non-Root Admin User & Disabled Root SSH (2027-01-01)

- **User creation:** Created standard Linux user `paul` on Proxmox (`adduser paul`) and saved the local account password in Bitwarden for `sudo` elevation.
- **`sudo` setup:** Installed `sudo` (`1.9.16p2-3+deb13u9`, not included on the base Debian/Proxmox install) via `apt install -y sudo`, added `paul` to the `sudo` group (`usermod -aG sudo paul`), and confirmed with `groups paul` (`paul : paul sudo users`).
- **Authorized keys deployment:** Copied the existing Ed25519 public key into `/home/paul/.ssh/authorized_keys` and enforced strict ownership and permissions (`chown -R paul:paul /home/paul/.ssh`, `chmod 700 /home/paul/.ssh`, `chmod 600 /home/paul/.ssh/authorized_keys`).
- **Pre-lockout verification:** Opened a second Windows PowerShell session (keeping the original `root@pve:~#` session open as a fallback), logged in as `paul@192.168.1.22`, and verified `sudo whoami` returned `root`.
- **Hardening drop-in update:** Updated `/etc/ssh/sshd_config.d/00-homelab-hardening.conf` to set `PermitRootLogin no`, validated syntax with `sudo sshd -t`, confirmed effective config with `sudo sshd -T | grep -i permitrootlogin` (`permitrootlogin no`), and ran `sudo systemctl reload ssh`.
- **Post-reload verification:** Confirmed direct `root` SSH login is rejected with `Permission denied (publickey)` from Windows PowerShell.
- **Client alias update:** Updated `~/.ssh/config` on Windows so `Host homelab` now connects as `User paul`; verified `ssh homelab` opens `paul@pve:~$`.
- **Recovery access:** `root@pam` remains available via the Proxmox Web UI (`https://192.168.1.22:8006/`) and physical console; elevated host tasks over SSH now run via `sudo` or `sudo -i`.

## Services & Projects

### Jellyfin Media Server & RTX 2060 GPU Passthrough (2027-01-01)

- **Host GPU driver:** Blacklisted `nouveau` and installed official NVIDIA Production driver `620.85.02` (CUDA `13.5`) on Proxmox VE `9.3-1` (kernel `7.0.14-37-pve`) with DKMS registration (`nvidia/620.85.02: installed`) for automatic rebuilds across kernel upgrades.
- **Boot persistence:** Configured `/etc/modules-load.d/nvidia.conf` (`nvidia`, `nvidia_uvm`, `nvidia_drm`) and `/etc/udev/rules.d/70-nvidia.rules` to initialize GPU device nodes automatically on headless boots.
- **Container architecture:** Created unprivileged Debian 13 (`trixie`) LXC `CT 100` (`jellyfin`, 4 vCPUs, 4 GB RAM, 512 MB swap, 250 GB thin-provisioned rootfs on `local-lvm`, `nesting=1`, `onboot=1`, LAN IP `192.168.1.38`).
- **Native GPU passthrough:** Mapped all six RTX 2060 character devices (`/dev/nvidia0`, `/dev/nvidiactl`, `/dev/nvidia-uvm`, `/dev/nvidia-uvm-tools`, `/dev/nvidia-caps/nvidia-cap1`, `/dev/nvidia-caps/nvidia-cap2`) into `CT 100` with `mode=0666`, and installed matching `620.85.02` user-space libraries inside the container using `--no-kernel-module`.
- **Jellyfin installation & libraries:** Added Jellyfin's signed DEB822 APT repository (`trixie`), installed `jellyfin` + `jellyfin-ffmpeg`, created `/srv/media/{movies,shows,music,books}` owned by `jellyfin:jellyfin` (`755`), and kept UPnP / automatic port mapping disabled for LAN-only privacy.
- **NVENC & family profiles:** Enabled **Nvidia NVENC** hardware acceleration with Turing-supported codecs (`H264`, `HEVC`, `MPEG2`, `VC1`, `VP8`, `VP9`, `HEVC 10bit`) and configured separate admin and family user profiles.
- **Verification:**
  - `sudo pct exec 100 -- nvidia-smi` confirmed RTX 2060 visibility (`620.85.02`, 6144 MiB VRAM) inside `CT 100`.
  - `su -s /bin/bash jellyfin -c "nvidia-smi -L"` confirmed non-root service access to `GPU 0: NVIDIA GeForce RTX 2060`.
  - `su -s /bin/bash jellyfin -c "/usr/lib/jellyfin-ffmpeg/ffmpeg -hide_banner -f lavfi -i testsrc=duration=5:size=1920x1080:rate=30 -c:v h264_nvenc -f null -"` encoded 150 frames of 1080p video via `h264_nvenc` in `0.90s` (`speed=5.42x`).
