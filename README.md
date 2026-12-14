# Arch Linux Installation & Daily Use Guide
**Setup:** Full UKI + CachyOS EAC v2 + Umbriel Wayland Compositor + Noctalia Shell + Custom ARGB Controller (`ergebeh`)

---

## System Architecture

* **NVMe Partition Layout (`/dev/nvme0n1` — GPT):**
  * `nvme0n1p1`: `1 GiB` FAT32 — EFI System Partition (`/boot/efi`)
  * `nvme0n1p2`: `4 GiB` swap (`ARCH_SWAP`)
  * `nvme0n1p3`: Remaining capacity formatted as Btrfs (`ARCH_LINUX`) with the `@`, `@home`, `@snapshots`, `@var_log`, and `@pkg` subvolumes
  * `/dev/sda1`: Secondary storage (`/mnt/wdblue`)
* **Bootloader & Kernels (Full UKI / No GRUB):**
  * **Three regular kernels (UKI / Unified Kernel Image):** `linux-zen` (primary), `linux` (mainline), and `linux-lts` (backup/recovery) are packaged as standalone `.efi` files that boot directly through UEFI and are automatically signed by `sbctl`.
  * **One EAC v2 kernel (`linux-cachyos-eac`):** Uses a separate boot path with `systemd-boot-cachyos-signed` so the official CachyOS signatures remain intact for Easy Anti-Cheat v2.
* **Desktop & Applications:** SDDM (`elegant-archlinux`) + **Umbriel** (Wayland compositor) + **Noctalia** (shell/panel) + **Alacritty** + **Dolphin, KDE Connect, and Kdenlive**.

---

> **Read before using:** This is a record of one working machine configuration, not a universal Arch Linux installer. Device names, firmware menus, package availability, and boot behavior can differ. The partitioning commands below erase `/dev/nvme0n1`; verify every device name before running them. Keep a separate backup of important data.

## Part 1: Arch Linux Installation (Live ISO -> `arch-chroot`)

### 1. Partitioning & Btrfs Subvolumes (Live ISO)
```bash
setfont ter-132b
ping -c 4 ping.archlinux.org
timedatectl set-ntp true

# Erase the existing partition table and create a new GPT layout on the NVMe drive
sgdisk --zap-all /dev/nvme0n1
parted -s /dev/nvme0n1 mklabel gpt
parted -s /dev/nvme0n1 mkpart ESP fat32 1MiB 1024MiB
parted -s /dev/nvme0n1 set 1 esp on
parted -s /dev/nvme0n1 mkpart primary linux-swap 1024MiB 5120MiB
parted -s /dev/nvme0n1 mkpart primary btrfs 5120MiB 100%

# Format the partitions
mkfs.fat -F32 -n "EFI" /dev/nvme0n1p1
mkswap -L "ARCH_SWAP" /dev/nvme0n1p2
swapon /dev/nvme0n1p2
mkfs.btrfs -f -L "ARCH_LINUX" /dev/nvme0n1p3

# Create Btrfs subvolumes
mount /dev/nvme0n1p3 /mnt
btrfs subvolume create /mnt/@
btrfs subvolume create /mnt/@home
btrfs subvolume create /mnt/@snapshots
btrfs subvolume create /mnt/@var_log
btrfs subvolume create /mnt/@pkg
umount /mnt

# Mount the subvolumes with zstd compression and SSD-friendly options
BTRFS_OPTS="noatime,compress=zstd:1,discard=async"
mount -o "$BTRFS_OPTS,subvol=@" /dev/nvme0n1p3 /mnt
mkdir -p /mnt/{boot/efi,home,.snapshots,var/log,var/cache/pacman/pkg,mnt/wdblue}

mount -o "$BTRFS_OPTS,subvol=@home" /dev/nvme0n1p3 /mnt/home
mount -o "$BTRFS_OPTS,subvol=@snapshots" /dev/nvme0n1p3 /mnt/.snapshots
mount -o "$BTRFS_OPTS,subvol=@var_log" /dev/nvme0n1p3 /mnt/var/log
mount -o "$BTRFS_OPTS,subvol=@pkg" /dev/nvme0n1p3 /mnt/var/cache/pacman/pkg

mount /dev/nvme0n1p1 /mnt/boot/efi
mount /dev/sda1 /mnt/mnt/wdblue
```

### 2. Mirrorlist, Base System & `arch-chroot`
```bash
reflector --country Indonesia,Singapore --protocol https --latest 10 --sort rate --save /etc/pacman.d/mirrorlist

pacstrap -K /mnt \
  base base-devel \
  linux linux-headers \
  linux-lts linux-lts-headers \
  linux-zen linux-zen-headers \
  linux-firmware amd-ucode \
  btrfs-progs neovim git nano \
  networkmanager sudo reflector \
  gnome-keyring libsecret polkit-gnome

genfstab -U /mnt >> /mnt/etc/fstab
arch-chroot /mnt
```

### 3. Basic Configuration Inside `arch-chroot`
```bash
# Time zone, locale, and console keymap
ln -sf /usr/share/zoneinfo/Asia/Jakarta /etc/localtime
hwclock --systohc
sed -i 's/^#en_US.UTF-8 UTF-8/en_US.UTF-8 UTF-8/' /etc/locale.gen
locale-gen
echo "LANG=en_US.UTF-8" > /etc/locale.conf
echo "KEYMAP=us" > /etc/vconsole.conf

# Hostname and hosts file
echo "archlinux" > /etc/hostname
cat << 'EOF' > /etc/hosts
127.0.0.1   localhost
::1         localhost
127.0.1.1   archlinux.localdomain archlinux
EOF

# User account and sudo
useradd -m -G wheel -s /bin/bash famouzak
passwd famouzak
passwd
sed -i 's/^# %wheel ALL=(ALL:ALL) ALL/%wheel ALL=(ALL:ALL) ALL/' /etc/sudoers

# Edit /etc/pacman.conf: enable Color, ILoveCandy, ParallelDownloads = 10, and uncomment [multilib]
nano /etc/pacman.conf
pacman -Syu
```

### 4. Add the `[cachyos]` Repository & Install Core Packages
Add `[cachyos]` at the **bottom** of `/etc/pacman.conf`. This keeps the system on official Arch packages while allowing the EAC kernel to come from CachyOS:

```bash
pacman-key --recv-keys F3B607488DB35A47 --keyserver keyserver.ubuntu.com
pacman-key --lsign-key F3B607488DB35A47

cat << 'EOF' > /etc/pacman.d/cachyos-mirrorlist
Server = https://cdn77.cachyos.org/repo/$arch/$repo
Server = https://mirror.cachyos.org/repo/$arch/$repo
EOF

cat << 'EOF' >> /etc/pacman.conf

[cachyos]
Include = /etc/pacman.d/cachyos-mirrorlist
EOF

pacman -Syu --needed cachyos-mirrorlist

# 1. CachyOS EAC kernel + signing key + signed systemd-boot + Secure Boot/TPM tools
# (Do NOT install linux-cachyos-eac-headers; this prevents DKMS modules from being built for the EAC kernel.)
pacman -S --needed \
  cachyos-eac-signing-key linux-cachyos-eac systemd-boot-cachyos-signed \
  efibootmgr sbctl sbsigntools tpm2-tools

# 2. Umbriel, Noctalia, Wayland portals, and GUI dependencies
pacman -S --needed \
  umbriel xdg-desktop-portal-umbriel xdg-desktop-portal \
  noctalia \
  sddm wayland egl-wayland xdg-user-dirs wl-clipboard \
  alacritty pacman-contrib \
  breeze-icons archlinux-xdg-menu \
  qt6-base qt6-declarative qt6-svg qt6-wayland qt5-wayland

# 3. Selected KDE applications + Snapper
pacman -S --needed dolphin kdeconnect kdenlive snapper inotify-tools
```

---

## Part 2: Full UKI, CachyOS EAC & SDDM Configuration

### 1. SDDM & Elegant Theme
```bash
git clone https://github.com/sniper1720/elegant-sddm-archlinux-theme.git /tmp/elegant-sddm
mkdir -p /usr/share/sddm/themes/ /etc/sddm.conf.d
cp -r /tmp/elegant-sddm/elegant-archlinux /usr/share/sddm/themes/
rm -rf /tmp/elegant-sddm

cat << 'EOF' > /etc/sddm.conf.d/theme.conf
[Theme]
Current=elegant-archlinux
EOF
```

### 2. Configure UKIs for Regular Kernels & the EAC Boot Path
1. Open `/etc/mkinitcpio.conf` (`nano /etc/mkinitcpio.conf`), change `MODULES=()` to `MODULES=(btrfs amdgpu)`, and make sure the `microcode` hook is present in `HOOKS=(...)`.
2. Create `/etc/kernel/cmdline` and configure the presets for all kernels:
   ```bash
   mkdir -pv /etc/kernel /boot/efi/EFI/{Boot,Linux,cachyos-eac} /boot/efi/loader/entries /etc/pacman.d/hooks

   ROOT_UUID=$(blkid -s UUID -o value /dev/nvme0n1p3)
   echo "root=UUID=${ROOT_UUID} rootflags=subvol=@ rw quiet splash" > /etc/kernel/cmdline

   # Disable fallback images to reduce ESP space usage
   sed -i "s|^PRESETS=('default' 'fallback')|PRESETS=('default')|" /etc/mkinitcpio.d/*.preset

   # linux-zen -> default UKI (/boot/efi/EFI/Boot/BOOTX64.efi)
   sed -i 's|^default_image=|#default_image=|' /etc/mkinitcpio.d/linux-zen.preset
   sed -i 's|^#*default_uki=.*|default_uki="/boot/efi/EFI/Boot/BOOTX64.efi"|' /etc/mkinitcpio.d/linux-zen.preset

   # linux -> UKI (/boot/efi/EFI/Linux/arch-linux.efi)
   sed -i 's|^default_image=|#default_image=|' /etc/mkinitcpio.d/linux.preset
   sed -i 's|^#*default_uki=.*|default_uki="/boot/efi/EFI/Linux/arch-linux.efi"|' /etc/mkinitcpio.d/linux.preset

   # linux-lts -> UKI (/boot/efi/EFI/Linux/arch-linux-lts.efi)
   sed -i 's|^default_image=|#default_image=|' /etc/mkinitcpio.d/linux-lts.preset
   sed -i 's|^#*default_uki=.*|default_uki="/boot/efi/EFI/Linux/arch-linux-lts.efi"|' /etc/mkinitcpio.d/linux-lts.preset

   # linux-cachyos-eac -> write the initramfs directly to the cachyos-eac directory on the ESP
   sed -i 's|^default_image=.*|default_image="/boot/efi/EFI/cachyos-eac/initramfs-linux-cachyos-eac.img"|' /etc/mkinitcpio.d/linux-cachyos-eac.preset
   ```

### 3. Copy CachyOS EAC Files, Generate Images & Register UEFI Boot Entries

> **Hardware-specific note:** The original kernel command line below includes `intel_iommu=on`, even though this documented machine uses an AMD Ryzen CPU. Verify the current CachyOS EAC requirements and your platform's IOMMU settings before reusing that parameter on another system. The command line is preserved here as part of the original tested configuration.
```bash
install -Dm644 /usr/lib/systemd/boot/efi/systemd-bootx64.efi.signed /boot/efi/EFI/cachyos-eac/systemd-bootx64.efi
install -Dm644 /boot/vmlinuz-linux-cachyos-eac /boot/efi/EFI/cachyos-eac/vmlinuz-linux-cachyos-eac
install -Dm644 /boot/amd-ucode.img /boot/efi/EFI/cachyos-eac/amd-ucode.img

# Generate three regular UKIs + the EAC initramfs
mkinitcpio -P

# systemd-boot entry for EAC v2
ROOT_UUID=$(blkid -s UUID -o value /dev/nvme0n1p3)
cat << EOF > /boot/efi/loader/entries/cachyos-eac.conf
title   CachyOS EAC
linux   /EFI/cachyos-eac/vmlinuz-linux-cachyos-eac
initrd  /EFI/cachyos-eac/amd-ucode.img
initrd  /EFI/cachyos-eac/initramfs-linux-cachyos-eac.img
options root=UUID=${ROOT_UUID} rootflags=subvol=@ rw lockdown=integrity lsm=landlock,lockdown,yama,integrity,bpf iommu.passthrough=0 module.sig_enforce=1 sysctl.kernel.kexec_load_disabled=1 intel_iommu=on
EOF

cat << 'EOF' > /boot/efi/loader/loader.conf
default cachyos-eac.conf
timeout 0
editor no
EOF

# Pacman script and hook to automatically copy EAC kernel and amd-ucode updates to the ESP
cat << 'EOF' > /usr/local/sbin/update-cachyos-eac-esp
#!/usr/bin/env bash
set -euo pipefail
ESP="/boot/efi"
SRC="/boot"
DEST="$ESP/EFI/cachyos-eac"
mountpoint -q "$ESP"
install -Dm644 "$SRC/vmlinuz-linux-cachyos-eac" "$DEST/vmlinuz-linux-cachyos-eac"
[[ -s "$SRC/amd-ucode.img" ]] && install -Dm644 "$SRC/amd-ucode.img" "$DEST/amd-ucode.img"
EOF
chmod +x /usr/local/sbin/update-cachyos-eac-esp

cat << 'EOF' > /etc/pacman.d/hooks/90-cachyos-eac-esp.hook
[Trigger]
Operation = Install
Operation = Upgrade
Type = Package
Target = linux-cachyos-eac
Target = amd-ucode

[Action]
Description = Synchronizing CachyOS EAC boot files to EFI
When = PostTransaction
Exec = /usr/local/sbin/update-cachyos-eac-esp
EOF

# Register four UEFI entries (the last-created entry becomes the first boot option)
efibootmgr --create --disk /dev/nvme0n1 --part 1 --label "CachyOS EAC" --loader '\EFI\cachyos-eac\systemd-bootx64.efi' --unicode
efibootmgr --create --disk /dev/nvme0n1 --part 1 --label "Arch Linux (LTS)" --loader '\EFI\Linux\arch-linux-lts.efi' --unicode
efibootmgr --create --disk /dev/nvme0n1 --part 1 --label "Arch Linux (Mainline)" --loader '\EFI\Linux\arch-linux.efi' --unicode
efibootmgr --create --disk /dev/nvme0n1 --part 1 --label "Arch Linux (Zen)" --loader '\EFI\Boot\BOOTX64.efi' --unicode

systemctl enable NetworkManager sddm
exit
umount -R /mnt
reboot
```

---

## Part 3: Post-Installation Setup

### 1. Enable TPM 2.0, IOMMU & Secure Boot (`sbctl`)
1. Enter the **BIOS** during the first reboot:
   * Enable **AMD CPU fTPM** (TPM 2.0) and **IOMMU** (`AMD-Vi`).
   * Open **Secure Boot** -> change the mode to **Custom** -> select **Reset to Setup Mode / Clear Keys** (choose *No* if asked about factory defaults). Keep **Secure Boot = Disabled** for now, then Save & Exit.
2. Boot into the **Umbriel** desktop, open **Alacritty**, then create and enroll the Secure Boot keys:
   ```bash
   sudo sbctl status
   sudo sbctl create-keys
   sudo sbctl enroll-keys --microsoft --custom
   sudo sbctl enroll-keys --append --partial db --custom --ignore-immutable
   sudo sbctl list-enrolled-keys

   # Sign the three regular UKIs (NEVER sign vmlinuz-linux-cachyos-eac!)
   sudo sbctl sign -s /boot/efi/EFI/Boot/BOOTX64.efi
   sudo sbctl sign -s /boot/efi/EFI/Linux/arch-linux.efi
   sudo sbctl sign -s /boot/efi/EFI/Linux/arch-linux-lts.efi
   sudo sbctl verify
   ```
3. Reboot into the BIOS (`systemctl reboot --firmware-setup`), set **Secure Boot -> Enabled** (User Mode), then Save & Exit.

### 2. Configure Snapper & Snap-Pac
```bash
# Check what is mounted at /.snapshots before changing anything.
findmnt /.snapshots

# Unmount the dedicated @snapshots subvolume.
# If this fails, STOP and investigate instead of forcing the unmount.
sudo umount /.snapshots

# Remove only the now-empty mountpoint directory.
# This must succeed; do not replace it with rm -rf.
sudo rmdir /.snapshots

# Create Snapper's root configuration. This creates a new placeholder
# /.snapshots subvolume, which will be replaced by the dedicated @snapshots mount.
sudo snapper -c root create-config /

# Delete only the placeholder subvolume created by the command above.
# Do NOT delete the @snapshots subvolume on the Btrfs filesystem.
sudo btrfs subvolume delete /.snapshots
sudo mkdir -p /.snapshots

# Mount the dedicated @snapshots subvolume defined in /etc/fstab.
sudo mount -a

# Verify that the correct Btrfs subvolume is mounted here before continuing.
findmnt /.snapshots
sudo btrfs subvolume show /.snapshots

sudo chmod 750 /.snapshots
sudo chown :wheel /.snapshots
sudo snapper -c root set-config ALLOW_USERS=famouzak SYNC_USER=yes
sudo systemctl enable --now snapper-timeline.timer snapper-cleanup.timer
sudo pacman -S --needed snap-pac
```

**Important:** The root Snapper configuration covers the root `@` subvolume. It does not automatically include `@home`, `@var_log`, `@pkg`, or the EFI System Partition. Snapshots are not a substitute for an external backup.

### 3. Start the Keyring Service & Configure Umbriel/Noctalia
After the first login to the Umbriel desktop, enable the user-level keyring socket. The packages were installed during the initial system installation, but this user service should be started from the logged-in desktop session (not from `arch-chroot`).

```bash
systemctl --user enable --now gnome-keyring-daemon.socket
```

Use one Polkit authentication agent only. This setup uses `polkit-gnome`, which was tested when installing the Fortnite Easy Anti-Cheat service. Do not also start `polkit-kde-agent`.

```bash
mkdir -p ~/.config/umbriel
cp /usr/share/umbriel/config.toml ~/.config/umbriel/config.toml
nano ~/.config/umbriel/config.toml
```
Adjust the following section in `~/.config/umbriel/config.toml`:
```toml
[general]
autostart = ["noctalia", "/usr/lib/polkit-gnome/polkit-gnome-authentication-agent-1"]
mod_key = "Super"
xwayland = true

[keybinds]
# Set Alacritty as the default terminal:
"Mod+Return" = { action = "spawn alacritty", repeat = false }

# Replace the default Mod+H (window-focus-left) binding with the Noctalia Control Center toggle:
# "Mod+H" = "window-focus-left"
"Mod+H" = { action = "spawn noctalia msg panel-toggle control-center", repeat = false }
```
Validate the configuration with `umbriel config validate`.

### 4. Set Up the Custom ARGB Controller (`ergebeh`)
The Adalight firmware is already stored on the Arduino Pro Micro (`ATmega32U4`) and does not need to be flashed again. Pin 2 controls the 24-LED strip, and Pin 3 controls the 12-LED fan:

```bash
sudo pacman -S --needed python-pyserial
sudo usermod -aG uucp $USER
sudo systemctl disable --now ModemManager 2>/dev/null; sudo systemctl mask ModemManager

printf 'SUBSYSTEM=="tty", ATTRS{idVendor}=="2341", ATTRS{idProduct}=="0036", MODE="0666", GROUP="uucp"\nSUBSYSTEM=="tty", ATTRS{idVendor}=="2341", ATTRS{idProduct}=="8036", SYMLINK+="ergebeh", MODE="0666", GROUP="uucp"\n' | sudo tee /etc/udev/rules.d/99-ergebeh.rules >/dev/null
sudo udevadm control --reload-rules && sudo udevadm trigger

mkdir -p ~/.local/bin ~/.config/systemd/user
cat << 'EOF' > ~/.local/bin/ergebeh
#!/usr/bin/env python3
import argparse
import colorsys
import glob
import math
import os
import random
import signal
import sys
import time
import serial

PORT = "/dev/ergebeh" if os.path.exists("/dev/ergebeh") else "/dev/ttyACM0"
BAUD = 115200
STRIP_COUNT = 24
FAN_COUNT = 12
TOTAL_LEDS = STRIP_COUNT + FAN_COUNT
PID_FILE = "/tmp/ergebeh.pid"

PRESETS = {
    "white":     (255, 255, 255),
    "warmwhite": (255, 195, 120),
    "warm":      (255, 160, 70),
    "gold":      (255, 175, 0),
    "yellow":    (255, 210, 0),
    "sunset":    (255, 95, 10),
    "amber":     (255, 110, 0),
    "red":       (255, 0, 0),
    "crimson":   (220, 0, 45),
    "green":     (0, 255, 0),
    "mint":      (0, 255, 130),
    "cyan":      (0, 255, 220),
    "blue":      (0, 80, 255),
    "deepblue":  (0, 20, 180),
    "purple":    (170, 0, 255),
    "magenta":   (255, 0, 120),
    "pink":      (255, 65, 160),
    "off":       (0, 0, 0),
}

def parse_color(val):
    v = val.strip().lower()
    if v in PRESETS:
        return PRESETS[v]
    v = v.lstrip("#")
    if len(v) == 6:
        return (int(v[0:2], 16), int(v[2:4], 16), int(v[4:6], 16))
    raise ValueError(f"Unknown color: '{val}'. Run 'ergebeh list' to see the available presets.")

def lerp_color(c1, c2, t):
    t = max(0.0, min(1.0, t))
    return (
        int(c1[0] + (c2[0] - c1[0]) * t),
        int(c1[1] + (c2[1] - c1[1]) * t),
        int(c1[2] + (c2[2] - c1[2]) * t),
    )

def hsv_to_rgb(h, s, v):
    r, g, b = colorsys.hsv_to_rgb(h % 1.0, s, v)
    return (int(r * 255), int(g * 255), int(b * 255))

def make_header(count):
    hi = (count - 1) >> 8
    lo = (count - 1) & 0xFF
    chk = hi ^ lo ^ 0x55
    return bytes([0x41, 0x64, 0x61, hi, lo, chk])

def send_frame(ser, pixels, brightness=1.0):
    buf = bytearray(make_header(TOTAL_LEDS))
    b = max(0.0, min(1.0, brightness))
    for r, g, bl in pixels:
        buf.append(int(r * b))
        buf.append(int(g * b))
        buf.append(int(bl * b))
    ser.write(buf)
    ser.flush()

def stop_existing():
    my_pid = os.getpid()
    parent_pid = os.getppid()
    if os.path.exists(PID_FILE):
        try:
            with open(PID_FILE, "r") as f:
                pid = int(f.read().strip())
            if pid not in (my_pid, parent_pid):
                os.kill(pid, signal.SIGTERM)
        except (ProcessLookupError, ValueError, PermissionError):
            pass
        try:
            os.remove(PID_FILE)
        except OSError:
            pass

    for pid_dir in glob.glob("/proc/[0-9]*"):
        try:
            pid = int(os.path.basename(pid_dir))
            if pid in (my_pid, parent_pid):
                continue
            with open(os.path.join(pid_dir, "cmdline"), "rb") as f:
                cmdline = f.read().decode("utf-8", errors="ignore")
            if "ergebeh" in cmdline and "python" in cmdline:
                os.kill(pid, signal.SIGTERM)
        except (ProcessLookupError, ValueError, PermissionError, OSError):
            continue
    time.sleep(0.08)

def daemonize():
    if os.fork() > 0:
        sys.exit(0)
    os.setsid()
    if os.fork() > 0:
        sys.exit(0)
    with open(os.devnull, "r+b", 0) as devnull:
        os.dup2(devnull.fileno(), sys.stdin.fileno())
        os.dup2(devnull.fileno(), sys.stdout.fileno())
        os.dup2(devnull.fileno(), sys.stderr.fileno())
    with open(PID_FILE, "w") as f:
        f.write(str(os.getpid()))

def get_cpu_temp():
    for name_path in glob.glob("/sys/class/hwmon/hwmon*/name"):
        try:
            with open(name_path, "r") as f:
                name = f.read().strip()
            if name in ("k10temp", "coretemp", "zenpower"):
                temp_path = os.path.join(os.path.dirname(name_path), "temp1_input")
                with open(temp_path, "r") as tf:
                    return int(tf.read().strip()) / 1000.0
        except OSError:
            continue
    return 45.0

def print_help_list():
    print("=== COLOR PRESETS ===")
    for k, rgb in PRESETS.items():
        print(f"  {k:<12} -> RGB{rgb}")
    print("\n=== LIGHTING MODES ===")
    modes = [
        ("solid [color]", "One solid color (default: white)"),
        ("dual [strip] [fan]", "Different colors for the strip and fans (default: cyan purple)"),
        ("gradient [c1] [c2]", "Static gradient from c1 to c2 (default: gold magenta)"),
        ("sunset", "Animated sunset gradient (golden yellow -> orange -> warm red)"),
        ("rainbow", "RGB rainbow flowing along the LEDs"),
        ("rainbow-sync", "All LEDs cycle through rainbow colors together"),
        ("breath [color]", "Breathing/fade in-out effect (default: white)"),
        ("wave [c1] [c2]", "Moving two-color wave (default: gold cyan)"),
        ("cyber", "Cyberpunk neon wave (cyan <-> magenta)"),
        ("aurora", "Northern lights effect (mint green, cyan, purple)"),
        ("fire", "Natural warm flickering fire effect"),
        ("ocean", "Deep ocean waves (dark blue & cyan)"),
        ("meteor [color]", "A comet passes with a fading tail (default: white)"),
        ("scanner [color]", "Back-and-forth Knight Rider effect (default: red)"),
        ("sparkle [color]", "Random sparkling stars (default: white)"),
        ("temp", "Real-time CPU temperature indicator (does not access the GPU)"),
        ("off", "Turn off all LEDs"),
    ]
    for m, desc in modes:
        print(f"  {m:<22} : {desc}")

def main():
    modes_list = [
        "solid", "dual", "gradient", "sunset", "rainbow", "rainbow-sync",
        "breath", "wave", "cyber", "aurora", "fire", "ocean",
        "meteor", "scanner", "sparkle", "temp", "off", "list"
    ]
    parser = argparse.ArgumentParser(prog="ergebeh", description="Custom CLI ARGB Controller")
    parser.add_argument("mode", choices=modes_list)
    parser.add_argument("colors", nargs="*")
    parser.add_argument("-b", "--brightness", type=float, default=0.8)
    parser.add_argument("-s", "--speed", type=float, default=1.0)
    parser.add_argument("-d", "--daemon", action="store_true")
    parser.add_argument("-p", "--port", default=PORT)
    args = parser.parse_args()

    if args.mode == "list":
        print_help_list()
        return

    stop_existing()

    static_modes = ("off", "solid", "dual", "gradient")
    if args.mode not in static_modes and args.daemon:
        daemonize()

    running = True
    def handle_sig(signum, frame):
        nonlocal running
        running = False
    signal.signal(signal.SIGTERM, handle_sig)
    signal.signal(signal.SIGINT, handle_sig)

    try:
        ser = serial.Serial(args.port, BAUD, timeout=0.5)
        time.sleep(0.1)
    except serial.SerialException as e:
        print(f"Failed to open {args.port}: {e}", file=sys.stderr)
        sys.exit(1)

    dt = 0.02

    try:
        if args.mode == "off":
            for _ in range(3):
                send_frame(ser, [(0, 0, 0)] * TOTAL_LEDS, 1.0)
                time.sleep(0.03)
        elif args.mode == "solid":
            c = parse_color(args.colors[0]) if args.colors else PRESETS["white"]
            for _ in range(3):
                send_frame(ser, [c] * TOTAL_LEDS, args.brightness)
                time.sleep(0.03)
        elif args.mode == "dual":
            c_strip = parse_color(args.colors[0]) if len(args.colors) >= 1 else PRESETS["cyan"]
            c_fan = parse_color(args.colors[1]) if len(args.colors) >= 2 else PRESETS["purple"]
            pixels = [c_strip] * STRIP_COUNT + [c_fan] * FAN_COUNT
            for _ in range(3):
                send_frame(ser, pixels, args.brightness)
                time.sleep(0.03)
        elif args.mode == "gradient":
            c1 = parse_color(args.colors[0]) if len(args.colors) >= 1 else PRESETS["gold"]
            c2 = parse_color(args.colors[1]) if len(args.colors) >= 2 else PRESETS["magenta"]
            pixels = [lerp_color(c1, c2, i / max(1, TOTAL_LEDS - 1)) for i in range(TOTAL_LEDS)]
            for _ in range(3):
                send_frame(ser, pixels, args.brightness)
                time.sleep(0.03)
        elif args.mode == "sunset":
            t = 0.0
            while running:
                pixels = []
                for i in range(TOTAL_LEDS):
                    wave = (math.sin(t * 1.4 * args.speed + i * 0.18) + 1.0) / 2.0
                    col = lerp_color((255, 195, 10), (255, 85, 5), wave * 2.0) if wave < 0.5 else lerp_color((255, 85, 5), (210, 25, 35), (wave - 0.5) * 2.0)
                    pixels.append(col)
                send_frame(ser, pixels, args.brightness)
                t += dt
                time.sleep(dt)
        elif args.mode == "rainbow":
            offset = 0.0
            while running:
                pixels = [hsv_to_rgb(offset + (i / TOTAL_LEDS), 1.0, 1.0) for i in range(TOTAL_LEDS)]
                send_frame(ser, pixels, args.brightness)
                offset = (offset + 0.005 * args.speed) % 1.0
                time.sleep(dt)
        elif args.mode == "rainbow-sync":
            hue = 0.0
            while running:
                send_frame(ser, [hsv_to_rgb(hue, 1.0, 1.0)] * TOTAL_LEDS, args.brightness)
                hue = (hue + 0.0025 * args.speed) % 1.0
                time.sleep(dt)
        elif args.mode == "breath":
            c = parse_color(args.colors[0]) if args.colors else PRESETS["white"]
            t = 0.0
            while running:
                wave = (math.sin(t * 2.4 * args.speed) + 1.0) / 2.0
                scale = (0.06 + 0.94 * (wave ** 1.7)) * args.brightness
                send_frame(ser, [c] * TOTAL_LEDS, scale)
                t += dt
                time.sleep(dt)
        elif args.mode == "wave":
            c1 = parse_color(args.colors[0]) if len(args.colors) >= 1 else PRESETS["gold"]
            c2 = parse_color(args.colors[1]) if len(args.colors) >= 2 else PRESETS["cyan"]
            t = 0.0
            while running:
                pixels = [lerp_color(c1, c2, (math.sin(t * 2.2 * args.speed + i * 0.3) + 1.0) / 2.0) for i in range(TOTAL_LEDS)]
                send_frame(ser, pixels, args.brightness)
                t += dt
                time.sleep(dt)
        elif args.mode == "cyber":
            t = 0.0
            while running:
                pixels = [lerp_color((0, 245, 255), (255, 0, 130), (math.sin(t * 2.0 * args.speed + i * 0.25) + 1.0) / 2.0) for i in range(TOTAL_LEDS)]
                send_frame(ser, pixels, args.brightness)
                t += dt
                time.sleep(dt)
        elif args.mode == "aurora":
            t = 0.0
            while running:
                pixels = []
                for i in range(TOTAL_LEDS):
                    w1 = (math.sin(t * 1.5 * args.speed + i * 0.2) + 1.0) / 2.0
                    w2 = (math.cos(t * 1.1 * args.speed - i * 0.15) + 1.0) / 2.0
                    c_mid = lerp_color((0, 255, 110), (0, 210, 255), w1)
                    pixels.append(lerp_color(c_mid, (140, 0, 255), w2 * 0.55))
                send_frame(ser, pixels, args.brightness)
                t += dt
                time.sleep(dt)
        elif args.mode == "fire":
            heat = [0.5] * TOTAL_LEDS
            while running:
                pixels = []
                for i in range(TOTAL_LEDS):
                    heat[i] = heat[i] * 0.65 + random.uniform(0.25, 1.0) * 0.35
                    col = lerp_color((140, 10, 0), (255, 75, 0), heat[i] / 0.55) if heat[i] < 0.55 else lerp_color((255, 75, 0), (255, 195, 20), (heat[i] - 0.55) / 0.45)
                    pixels.append(col)
                send_frame(ser, pixels, args.brightness)
                time.sleep(max(0.02, 0.05 / args.speed))
        elif args.mode == "ocean":
            t = 0.0
            while running:
                pixels = [lerp_color((0, 25, 160), (0, 235, 220), ((math.sin(t * 1.8 * args.speed + i * 0.28) + 1.0) / 2.0) ** 1.3) for i in range(TOTAL_LEDS)]
                send_frame(ser, pixels, args.brightness)
                t += dt
                time.sleep(dt)
        elif args.mode == "meteor":
            c = parse_color(args.colors[0]) if args.colors else PRESETS["white"]
            trail = [[0.0, 0.0, 0.0] for _ in range(TOTAL_LEDS)]
            pos = 0.0
            while running:
                for i in range(TOTAL_LEDS):
                    trail[i] = [v * 0.84 for v in trail[i]]
                trail[int(pos) % TOTAL_LEDS] = [float(c[0]), float(c[1]), float(c[2])]
                send_frame(ser, [(int(r), int(g), int(b)) for r, g, b in trail], args.brightness)
                pos = (pos + 0.45 * args.speed) % TOTAL_LEDS
                time.sleep(dt)
        elif args.mode == "scanner":
            c = parse_color(args.colors[0]) if args.colors else PRESETS["red"]
            trail = [[0.0, 0.0, 0.0] for _ in range(TOTAL_LEDS)]
            pos, direction = 0.0, 1
            while running:
                for i in range(TOTAL_LEDS):
                    trail[i] = [v * 0.85 for v in trail[i]]
                idx = max(0, min(TOTAL_LEDS - 1, int(round(pos))))
                trail[idx] = [float(c[0]), float(c[1]), float(c[2])]
                send_frame(ser, [(int(r), int(g), int(b)) for r, g, b in trail], args.brightness)
                pos += direction * 0.4 * args.speed
                if pos >= TOTAL_LEDS - 1:
                    pos, direction = float(TOTAL_LEDS - 1), -1
                elif pos <= 0:
                    pos, direction = 0.0, 1
                time.sleep(dt)
        elif args.mode == "sparkle":
            c = parse_color(args.colors[0]) if args.colors else PRESETS["white"]
            base = (int(c[0] * 0.08), int(c[1] * 0.08), int(c[2] * 0.08))
            pixels = [base] * TOTAL_LEDS
            while running:
                pixels = [lerp_color(p, base, 0.25) for p in pixels]
                for _ in range(random.randint(1, 3)):
                    pixels[random.randint(0, TOTAL_LEDS - 1)] = c
                send_frame(ser, pixels, args.brightness)
                time.sleep(max(0.02, 0.05 / args.speed))
        elif args.mode == "temp":
            while running:
                temp = get_cpu_temp()
                ratio = max(0.0, min(1.0, (temp - 40.0) / 40.0))
                send_frame(ser, [hsv_to_rgb(0.52 * (1.0 - ratio), 1.0, 1.0)] * TOTAL_LEDS, args.brightness)
                time.sleep(0.5)
    finally:
        ser.close()
        if os.path.exists(PID_FILE):
            try:
                with open(PID_FILE, "r") as f:
                    if int(f.read().strip()) == os.getpid():
                        os.remove(PID_FILE)
            except Exception:
                pass

if __name__ == "__main__":
    main()
EOF
chmod +x ~/.local/bin/ergebeh

grep -q '.local/bin' ~/.profile || echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.profile
grep -q '.local/bin' ~/.bashrc || echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc

cat << 'EOF' > ~/.config/systemd/user/ergebeh.service
[Unit]
Description=Custom ARGB Controller (ergebeh)
After=default.target

[Service]
Type=simple
ExecStart=%h/.local/bin/ergebeh rainbow-sync -b 0.8 -s 2
SuccessExitStatus=SIGTERM
Restart=on-failure
RestartSec=2

[Install]
WantedBy=default.target
EOF

systemctl --user daemon-reload
systemctl --user enable --now ergebeh.service
```

### 5. Install Yay, AMD Gaming Drivers, Audio, OBS & Flatpak
```bash
git clone https://aur.archlinux.org/yay.git /tmp/yay
cd /tmp/yay && makepkg -si --noconfirm && cd ~ && rm -rf /tmp/yay

sudo pacman -S --needed \
  mesa lib32-mesa \
  vulkan-radeon lib32-vulkan-radeon \
  libva-mesa-driver lib32-libva-mesa-driver \
  lib32-vulkan-icd-loader vulkan-icd-loader vulkan-tools \
  pipewire pipewire-pulse pipewire-alsa pipewire-jack \
  wireplumber pavucontrol easyeffects \
  lsp-plugins-lv2 calf alsa-utils \
  steam wine-staging winetricks \
  gamemode lib32-gamemode gamescope \
  mangohud lib32-mangohud goverlay lact \
  obs-studio obs-studio-plugin-browser \
  ffmpeg vlc mpv gstreamer \
  gnutls lib32-gnutls giflib \
  v4l2loopback-dkms v4l2loopback-utils \
  flatpak

sudo usermod -aG gamemode famouzak
sudo systemctl enable --now lactd

yay -S --needed brave-bin darkly-bin protonplus lib32-giflib

sudo flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
sudo flatpak install flathub org.vinegarhq.Sober
```

---

## Part 4: Kernel Usage & Switching Between Kernels

### 1. Purpose of Each Kernel

| UEFI Boot Entry | Kernel | Main Purpose | Module & DKMS Notes |
| :--- | :--- | :--- | :--- |
| **`Arch Linux (Zen)`** *(Default)* | `linux-zen` | **Daily use, Steam/Proton gaming, OBS, and editing** | DKMS modules (`v4l2loopback-dkms`, etc.) are available and work normally. |
| **`CachyOS EAC`** | `linux-cachyos-eac` | **For games that require Easy Anti-Cheat v2** (Fortnite, etc.) | Lockdown is enabled and `module.sig_enforce=1`. Third-party DKMS modules are not loaded. |
| **`Arch Linux (Mainline)`** | `linux` | **Backup with the latest mainline kernel** | Use it if `linux-zen` has a regression after an update. |
| **`Arch Linux (LTS)`** | `linux-lts` | **Recovery kernel & Btrfs snapshot rollback** | Intended as a recovery option for system repair or Snapper rollback. |

### 2. Switch to the EAC v2 Kernel for Gaming
The system normally boots into **`Arch Linux (Zen)`**. To boot **`CachyOS EAC`** once without entering the BIOS:

1. Find the boot entry ID for `CachyOS EAC` (for example, `0000`):
   ```bash
   efibootmgr
   ```
2. Set `--bootnext` to that ID, then reboot:
   ```bash
   sudo efibootmgr --bootnext 0000 && reboot
   ```
   *(Manual alternative: press the motherboard Boot Menu key, such as `F12`, during startup and select **CachyOS EAC**.)*
3. **Return to the daily kernel (`linux-zen`):** `--bootnext` applies to **one boot only**. After gaming, run a normal `reboot`; the PC should return to **`Arch Linux (Zen)`** automatically.

### 3. Verify EAC v2 Kernel & Secure Boot Status
While running the `CachyOS EAC` kernel, run these commands to check the relevant EAC v2 security settings:
```bash
uname -r                                      # Should end with -cachyos-eac
sudo sbctl status                             # Expected: Secure Boot enabled, Setup Mode disabled
cat /sys/kernel/security/lockdown             # Expected output: [integrity]
cat /proc/sys/kernel/kexec_load_disabled      # Expected value: 1
cat /sys/module/module/parameters/sig_enforce # Expected value: Y
```

### 4. Roll Back a Btrfs Snapshot (Without GRUB)
If a system update causes problems:
1. Press `F12` during startup (or run `sudo efibootmgr --bootnext <ID_LTS> && reboot`) to boot into **`Arch Linux (LTS)`**.
2. List the snapshots and roll back to one created before the update:
   ```bash
   sudo snapper list
   sudo snapper rollback <snapshot_number>
   reboot
   ```

---

## Part 5: Daily Usage Guide

### 1. Umbriel & Noctalia Navigation
* **`Super + Return`**: Open the **Alacritty** terminal.
* **`Super + H`**: Toggle the Noctalia **Control Center** panel (Home tab).
* **Reload Umbriel configuration:** Changes to `~/.config/umbriel/config.toml` are applied in real time when the file is saved; logging out is not required.

### 2. RGB Lighting Control (`ergebeh`)
When you log in to the desktop, `ergebeh.service` automatically starts the default `rainbow-sync -b 0.8 -s 2` animation at approximately 50 FPS:

* **Switch to another color or mode from the terminal** (the previous process is stopped automatically to avoid conflicts):
  ```bash
  ergebeh solid white -b 0.7          # Pure white
  ergebeh solid warmwhite -b 0.75     # Warm white
  ergebeh dual cyan purple -b 0.8     # Cyan strip, purple fans
  ergebeh sunset -d -b 0.8            # Animated sunset gradient
  ergebeh aurora -d -b 0.75           # Aurora animation
  ergebeh temp -d -b 0.8              # Real-time CPU temperature indicator
  ergebeh off                         # Turn off all LEDs
  ergebeh list                        # Show all 18 colors and 16 modes
  ```
* **Return to the default rainbow animation (`systemd`):**
  ```bash
  systemctl --user start ergebeh.service
  ```
* **Change the default mode at login:** Edit the `ExecStart=` line in `~/.config/systemd/user/ergebeh.service` (without the `-d` flag), then run `systemctl --user daemon-reload && systemctl --user restart ergebeh.service`.

### 3. Routine System Maintenance
* **System updates:** Run `sudo pacman -Syu` or `yay` as usual. The `mkinitcpio` and `sbctl` hooks are expected to rebuild and sign the three regular UKIs. The `90-cachyos-eac-esp.hook` copies the updated `linux-cachyos-eac` kernel and `amd-ucode.img` to `/boot/efi/EFI/cachyos-eac/`.
* **Clean the package cache:** Run `sudo paccache -rk2` periodically to keep the `@pkg` subvolume from growing unnecessarily.
