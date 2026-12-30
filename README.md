#### Void Live Umno (Umbriel + Noctalia Edition) — v1.0.5

Custom, lightweight, security-hardened **Void Linux** live & installable ISO image tailored for **Apple MacBook Pro (Mid 2014)**, **iMac**, and standard **x86_64** hardware. Built around the native **Umbriel** Wayland compositor and **Noctalia Shell**, the final compressed image stays well under **2.0 GiB (1.8 GiB)** for single-file distribution.

#### ✨ Key Features

* **Native Wayland Desktop & Dynamic Bar Layouts (`Mod+Alt+L`):** Powered by **Umbriel** + **Noctalia Shell** with deterministic PipeWire audio startup, native screen locking (`Mod+L`), `elogind` suspend integration, and a portable `fuzzel`-powered Noctalia bar layout switcher (`switch-layout.sh`).
* **Out-of-the-Box Apple MacBook Hardware Support:**
  * Automatic DMI hardware detection in `/etc/rc.local` loads the proprietary Broadcom `wl` driver (compiled dynamically via DKMS against the exact ISO kernel) while blacklisting conflicting open-source modules (`b43`, `bcma`, `ssb`, `brcmsmac`).
  * Includes `mbpfan` thermal daemon and udev keyboard backlight permissions out of the box.
* **Smart Hardware-Pruning Local Installer (`void-installer`):**
  * Scans target PCI/DMI hardware (`lspci`, DMI `product_name`) during local installation to automatically prune unused Broadcom/DKMS packages, non-Apple utilities (`mbpfan`, `mac-fdisk`), and unused GPU/Wi-Fi firmware directories, then builds a tailored `--hostonly` initramfs for faster boot times.
* **Bluetooth & Audio Ready Out of the Box:**
  * Pre-installed `bluez`, `bluetui` (TUI Bluetooth manager), and `libspa-bluetooth` for seamless PipeWire Bluetooth audio routing, with `bluetoothd` enabled by default.
* **Custom Russian Phonetic Layout (`ru_jp`):**
  * Automatically bundles the custom `/usr/share/xkeyboard-config-2/symbols/ru_jp` XKB layout (`us,ru_jp,ee`) into both the live ISO and full disk installations so Wayland terminals (`kitty`) and compositors compile keymaps cleanly out of the box.
* **Pre-Session TUI Wi-Fi Wizard:**
  * Automatically scans wireless networks and prompts for connection via `dialog` + `nmcli` on `TTY1` right after auto-login (`anon`), ensuring internet access is ready before `post-install` or the desktop starts.
* **Interactive Post-Install Setup Tool (`post-install`):**
  * Features a `dialog` checklist where every optional application can be toggled individually (`superfile`, `fresh`, `cliamp`, `firefox`, `pastel`, `leaf`, `ghgrab`, `tuitube`, `trix`, and `cue-tui`), with automatic `rust`/`cargo` and `deno` dependency bootstrapping.
* **Network Hardening by Default:**
  * Configured with strict `nftables` stateful firewall rules (default drop policy) and hardened `sysctl` kernel network parameters.

#### 🚀 Boot & First-Login Workflow

1. **Auto-Login (`anon`):** Boots directly into `Umbriel` with automatic hardware detection (`/etc/rc.local`) and `NetworkManager` initialization.
2. **Wi-Fi Connection Wizard (`wifi-connect.sh`):** Scans nearby Wi-Fi networks, displays signal strength/security, and connects to your chosen network (or lets you skip to offline mode).
3. **Interactive Post-Install Setup (`post-install.sh`):** Lets you optionally select TUI/GUI apps via checklist and configures user group permissions (`_seatd`, `input`, `bluetooth`, `fcron`) plus automated `fcron` jobs.
4. **Desktop Launch:** Starts the **Umbriel + Noctalia** Wayland session (`exec dbus-run-session start-umbriel`).

#### 🛠️ Building the ISO

##### Prerequisites

Run on an **x86_64 Void Linux** host with `void-mklive` dependencies installed (`bash`, `xz`, `squashfs-tools`, `xorriso`, `grub-x86_64-efi`, `syslinux`, `curl`).

##### Build Command

```bash
chmod +x build-live-iso-umno-v1.0.5.sh
./build-live-iso-umno-v1.0.5.sh
```

The script automatically:

1. Logs all build output (with ANSI color codes stripped) to `/home/jp/snapshots/build_logs/build-umno-YYYYMMDD-HHMMSS.log`.
2. Rebuilds `./included_files` from `my-overlay/` and injects XBPS `noextract` size-reduction rules.
3. Copies `umbriel`, `noctalia`, their shared libraries, fonts, custom `ru_jp` XKB symbols, and filtered `.desktop` shortcuts.
4. Normalizes user paths inside Noctalia layouts/configs (`$HOME` and `/usr/local/share/icons`) and strips personal logs, git packfiles, backups, and zip archives from `/etc/skel` before SquashFS packaging.
5. Enables runit services (`seatd`, `dbus`, `elogind`, `NetworkManager`, `mbpfan`, `bluetoothd`, `alsa`, `polkitd`, `nftables`, `fcron`).
6. Injects `/etc/rc.local`, Broadcom module blacklists, `nftables` firewall rules, `sysctl` hardening, and the hardware-pruning `void-installer`.
7. Builds the compressed ISO image at `/home/jp/snapshots/void-live-umno-v1.0.5.iso`.

#### 💾 Writing to a USB Drive

1. Identify your USB device letter (e.g., `/dev/sdb`):

```bash
lsblk
```

2. Flash the ISO directly using `dd`:

```bash
sudo dd bs=4M if=/home/jp/snapshots/void-live-umno-v1.0.5.iso of=/dev/sdX conv=fsync status=progress
```

---

## 🚀 Booting & Getting Started

1. **Fast TTY1 Boot:** The ISO boots quickly and smoothly straight into `TTY1` with an interactive greeting menu.
2. **Login:** Log in using standard Void Linux live credentials (`anon` or `root`).
3. **Launch Graphical Session (Umbriel + Noctalia):**
   If you choose not to auto-launch from the post-boot prompt, start the desktop manually with:
   ```bash
   exec dbus-run-session start-umbriel
   ```
4. **Key Shortcuts:**
   * **`Mod+L`**: Lock screen via Noctalia (`noctalia msg session lock`).
   * **`Mod+Alt+L`**: Switch, save, or delete Noctalia bar layouts (`switch-layout.sh`).
   * **`Mod+Alt+U`**: Open interactive hotkey cheatsheet.

> **[!IMPORTANT] Wi-Fi Troubleshooting**
> While the build script compiles the `wl` kernel module via DKMS against the exact ISO kernel and includes `b43-fwcutter`, if Wi-Fi does not initialize immediately after booting the live environment, open a terminal and run:
> ```bash
> sudo depmod -a
> sudo modprobe wl
> ```

> **[!TIP] Enabling Smartphone MTP Support**
> Bluetooth (`bluez`, `bluetui`, `libspa-bluetooth`) works out of the box. To add smartphone MTP file transfers after installation, run:
> ```bash
> sudo xbps-install -S gvfs-mtp libmtp simple-mtpfs
> ```

---

## 🟢 What's Working

* **Fast Boot & Interactive TTY Menu:** Boots straight into `TTY1` with an automated Wi-Fi wizard and optional post-install checklist (`/usr/local/bin/post-install`).
* **Streamlined Core Services:** Pre-configured and active daemons without conflicting network managers:
  * `dbus`, `seatd`, `elogind`, `udevd`, `acpid`
  * `NetworkManager`, `wpa_supplicant` (`dhcpcd` removed to avoid conflicts)
  * `bluetoothd`, `fcron`, `sshd`, `agetty`, `nftables`, `mbpfan`
* **Native Power & Lock Management:** Integrated `elogind` suspend handling and screen locking directly inside **Noctalia** (no `swayidle` or `swaylock` needed).
* **Dynamic Noctalia Bar Layouts:** Switch between saved bar layouts (`transperent_islands`, `wide_left`, `TL-corner`) or save new portable layouts on the fly via `Mod+Alt+L`.
* **Apple Hardware Support:** Out-of-the-box support for the MacBook Pro Trackpad, PipeWire audio stack, and `mbpfan` thermal control.
* **Bluetooth & PipeWire Audio:** Pre-configured with `bluez`, `bluetui`, and `libspa-bluetooth`.
* **Automated Wi-Fi Drivers:** Automatically detects Wi-Fi hardware and compiles Broadcom `wl` via DKMS + `b43-fwcutter` (tested on MacBook Pro Mid 2014 and iMac 8,1).
* **Custom Russian Layout (`ru_jp`):** Tailored Russian keyboard layout (`us,ru_jp,ee`) bundled into `/usr/share/xkeyboard-config-2/symbols/ru_jp` with custom hotkey bindings.
* **Pre-installed Software:** Includes `kitty`, `fuzzel`, `mpv`, `hblock`, `btop`, `fuzzypkg`, `bluetui`, `curl`, and `fcron`.
* **Optional Post-Install Software (`post-install`):** Interactive checklist for `superfile`, `fresh`, `cliamp`, `firefox`, `pastel`, `leaf`, `ghgrab`, `tuitube`, `trix`, and `cue-tui`.
* **Hardware-Pruning Void Installer:** Equipped with a customized `void-installer` that strips unused drivers/firmware per target machine and builds a host-only `initramfs`.

---

## 🔴 Not Working

* Please open an issue if you encounter any bugs.

---

## 💻 Hardware Compatibility

This build has been compiled and tested on:
* **MacBook Pro (Mid 2014)**
* **iMac 8,1**
