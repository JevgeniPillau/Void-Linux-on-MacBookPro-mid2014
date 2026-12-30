#### Changelog – void-live-umno-v1.0.5 (Umbriel + Noctalia Edition)

#### Summary

Release **v1.0.5** delivers a hardware-aware local disk installer (`void-installer`) with automatic driver/firmware pruning and host-only `initramfs` generation, makes Noctalia's dynamic bar layout switcher (`Mod+Alt+L`) portable across all usernames, resolves post-install XKB keyboard mapping and `fcron` permission issues, adds out-of-the-box Bluetooth + PipeWire audio support, introduces an interactive optional software checklist in `post-install.sh`, and keeps the final compressed ISO size at **1.8 GiB**.

#### 💿 Hardware-Pruning Local Installer (`void-installer`) (v1.0.5)

* **Automatic Hardware Scan & Driver/Firmware Pruning (`prune_unused_hardware`):**
  * Added PCI (`lspci -nn`) and DMI (`product_name`) detection during local disk installation in `installer.sh`.
  * Automatically removes `broadcom-wl-dkms`, `b43-fwcutter`, `dkms`, `linux-headers`, and `/etc/modprobe.d/broadcom.conf` when no Broadcom Wi-Fi chip is present (or strips unused Intel/Atheros/MediaTek/Realtek Wi-Fi firmware blobs on Broadcom Macs).
  * Automatically removes `mbpfan` (and its runit service symlink) plus `mac-fdisk` on non-Apple hardware.
  * Prunes unused GPU firmware directories (`amdgpu`/`radeon`, `nvidia`, `i915`/`xe`) based on the target machine's detected GPU.
* **Host-Only `initramfs` Generation:**
  * Switched target `dracut` rebuilds from `--no-hostonly` to `dracut --hostonly --force`, producing a much smaller `/boot/initrd` tailored strictly to the installed hardware.
* **Preserved Post-Install Tooling:**
  * Kept `dialog` installed on the target system so `post-install` and `wifi-connect.sh` work out of the box after reboot, and ensured both `/usr/bin/void-installer` and `/usr/sbin/void-installer` are cleaned up post-install.

#### 🎨 Portable Noctalia Bar Layout Switcher (`Mod+Alt+L`) (v1.0.5)

* **Dynamic `$HOME` Expansion & Portable Saving (`switch-layout.sh`):**
  * Updated `~/.config/noctalia/switch-layout.sh` so saving a new bar layout normalizes the active user's `$HOME` to literal `\$HOME`, and switching layouts expands `\$HOME` (and `/home/jp`) into the active user's real `$HOME` path in `~/.local/state/noctalia/settings.toml`.
* **Build-Time Path Normalization:**
  * Updated `build-live-iso-umno-v1.0.5.sh` to rewrite host icon paths (`/home/jp/.local/share/icons/`) to system-wide `/usr/local/share/icons/`, normalize `layouts/*.toml` to `$HOME/`, set `/home/anon/` in the live active `settings.toml`, and ensure Noctalia `.sh`/`.py` scripts remain executable.

#### 🛠️ Post-Install & Keyboard Fixes (v1.0.5)

* **Custom XKB Layout (`ru_jp`) ISO Bundling:**
  * Fixed an issue on freshly installed systems where `XKB_DEFAULT_LAYOUT="us,ru_jp,ee"` failed to compile in `libxkbcommon` (preventing Wayland clients like `kitty` from receiving keyboard input) because Void stores XKB symbols in `/usr/share/xkeyboard-config-2/symbols/`.
  * `build-live-iso-umno-v1.0.5.sh` now copies `/usr/share/xkeyboard-config-2/symbols/ru_jp` from the build host into the ISO rootfs so both live and installed systems work immediately.
* **Out-of-the-Box Bluetooth & PipeWire Audio:**
  * Added `bluez`, `bluetui` (TUI Bluetooth manager), and `libspa-bluetooth` (PipeWire Bluetooth audio module) directly to the ISO package list so `bluetoothd` and the `bluetooth` system group exist immediately on boot and after disk installation.
* **Fixed `fcrontab` Permission Denied Error:**
  * Updated `post-install.sh` to add the user to the `fcron` group (`usermod -aG _seatd,input,bluetooth,fcron "$USER"`) and execute `sudo fcrontab -u "$USER" /usr/local/share/fcron.jobs` and `sudo fcrontab -z`, eliminating `Permission denied` errors when initializing `/var/spool/fcron`.
* **Permanent `PATH` for Cargo & Deno in `.bash_profile`:**
  * Exported `$HOME/.local/bin`, `$HOME/.cargo/bin`, and `$HOME/.deno/bin` globally in `/etc/skel/.bash_profile` outside the `TTY1` guard so Cargo- and Deno-installed tools are immediately available across all terminals and TTYs.

#### 📦 Interactive Optional `post-install.sh` Checklist (v1.0.5)

* **All Applications Made Optional via `dialog --checklist`:**
  * Replaced mandatory installs with a multi-select TUI checklist where all 10 optional apps start unchecked (`off`):
    * `superfile` (official installer)
    * `fresh` (official musl release installer)
    * `cliamp` (official installer)
    * `firefox` (via `xbps`)
    * `pastel` (compiled via `cargo`)
    * `leaf` (Markdown reader via official installer)
    * `ghgrab` (compiled via `cargo`)
    * `tuitube` (compiled via `cargo` with automatic `deno` and `yt-dlp` dependency setup)
    * `trix` (`Doswind/trix-effects` compiled via `cargo install --git`)
    * `cue-tui` (downloads the `.xbps` release from GitHub, indexes it locally via `xbps-rindex`, and installs via `xbps-install`)
* **Automatic Rust/Cargo & Deno Bootstrapping:**
  * Added `ensure_cargo` (installs `rust`, `base-devel`, `pkg-config`, and `openssl-devel` via `xbps` on demand) and `ensure_deno` helpers so Rust crates compile cleanly without manual prerequisite setup.

#### 🏗️ Build Pipeline Logging & `/etc/skel` Cleanup (v1.0.5)

* **Embedded Timestamped Build Logging:**
  * Added automatic `exec > >(tee ...)` logging to `/home/jp/snapshots/build_logs/build-umno-YYYYMMDD-HHMMSS.log` with ANSI color escape codes stripped for clean plain-text inspection.
* **Deep `/etc/skel` & Font Cache Deduplication:**
  * Added an automated cleanup step before SquashFS compression that purges Noctalia plugin `.git/objects/pack` caches, clipboard/notification history (`*.enc`), editor/app logs (`fresh`, `btop.log`, `superfile.log`), `umbriel-settings` backups, `__pycache__`/`pycache` directories, `Downloads`, and redundant font `.zip` archives—keeping the final ISO at **1.8 GiB**.

---

#### Previous Highlights from v1.0.3

* **Compositor Migration (`niri` → `umbriel`):** Replaced `niri` with the **Umbriel** Wayland compositor paired with **Noctalia Shell**, native Noctalia lock screen (`Mod+L`), `elogind` suspend integration, and deterministic PipeWire startup.
* **Pre-Desktop TUI Wi-Fi Wizard (`wifi-connect.sh`):** Added an interactive `dialog` + `nmcli` Wi-Fi connection wizard on `TTY1` ahead of post-install and desktop startup.
* **Dynamic Broadcom `wl` DKMS & Network Hardening:** Configured dynamic `broadcom-wl-dkms` compilation, `mbpfan`, `nftables` default-drop firewall rules, `sysctl` hardening, and XBPS `noextract` rules (`99-noextract.conf`).

#### 💾 Flashing Instructions

Write directly to your USB drive (replace `/dev/sdX` with your target device from `lsblk`):

```bash
lsblk # identify target USB drive letter, e.g., /dev/sdb
sudo dd bs=4M if=/home/jp/snapshots/void-live-umno-v1.0.5.iso of=/dev/sdX conv=fsync status=progress
```
