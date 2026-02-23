Welcome to the Lumen-M5-Ofc-Repo wiki!

# Lumen M5 - Milestone 5

**Status:** Pre-boot (nothing compiled yet – infrastructure & planning phase)  
**Codename:** M5 – "Milestone 5"  
**Target completion focus:** Distro completeness · Custom implementations · Better compressing workflow · Phone support deprecation  
**Base:** Debian (sid / testing) + postmarketOS tools & infrastructure  
**Primary architecture (M5 onwards):** x86_64  
**Secondary / legacy architecture:** ARMv7 (32-bit, Cortex-A15 compatible – shamu / Nexus 6) – **being deprecated**  
**Device family being dropped in M5:** All phone / mobile targets (Moto Nexus 6, other ARMv7a devices)  
**New focus:** PC-class hardware (laptops, mini-PCs, desktops, single-board computers with good mainline support)

## Goals of Milestone 5

- Reach functional distro completeness on x86_64 hardware
- Replace or heavily customize large parts of postmarketOS stack that were phone/mobile oriented
- Implement better compression & image producing workflow (target: smaller images, faster flash / dd / writing times)
- Officially deprecate and phase out all phone-specific support (ARMv7, modem handling, touch-first UI assumptions, etc.)
- Establish Lumen as a serious, minimalist, technical, Debian-based OS suitable for real hardware in 2026

## Key Decisions Already Made for M5

- Base distribution → Debian sid (rolling) as primary package source
- postmarketOS → used only for:
  - pmbootstrap tooling (heavily modified / forked)
  - device/kernel packaging infrastructure concepts
  - initramfs & mkinitcpio style early userspace logic
- Kernel → mainline (not Android Common Kernel anymore)
- Bootloader support → systemd-boot + UKI (unified kernel images) preferred path on x86_64
  - GRUB still supported as fallback
- Init system → systemd (no plans to switch)
- Filesystem defaults → btrfs (with zstd:2–3 compression) or ext4
- Image output targets:
  - Raw .img (dd-able)
  - .qcow2 (for qemu / virtual machines)
  - .iso (hybrid live + install medium)

## Why Phone Support Is Being Deprecated

- Nexus 6 (shamu) hardware is now 11+ years old
- ARMv7 32-bit userland is effectively dead upstream
- Maintaining dual 32-bit ARM + 64-bit x86_64 workflows became unsustainable
- Focus shifted to actually usable daily-driver hardware in 2026 (old ThinkPads, NUCs, mini-PCs, Framework laptops, etc.)
- No realistic path to maintain modem, cameras, sensors, power management at acceptable level on Nexus 6 anymore

## Current M5 Work Areas (as of start of milestone)

1. Fork & heavily modify pmbootstrap
   - Drop all android-related code paths
   - Remove touchscreen / input stack assumptions
   - Add proper x86_64 profile & desktop use-case defaults

2. Package selection & metapackages
   - Create lumen-base, lumen-desktop-minimal, lumen-full, etc.
   - Decide between GNOME, KDE Plasma, sway, or something more custom

3. Image compression & size reduction strategy
   - zstd --long for squashfs / erofs
   - casync / zchunk / imgdiff style differential updates (future)
   - Experiment with erofs for read-only /system-like partitions

4. First boot / installer experience
   - Calamares or custom systemd-based firstboot setup
   - No Anbox / Waydroid / Android container in M5 scope

5. Kernel config baseline for x86_64
   - Mainline kernel 6.12 / 6.13 expected
   - Enable zstd-compressed initramfs
   - UKI support mandatory

## Build commands skeleton (very early / subject to change)

```bash
# (inside your git clone of the modified pmbootstrap fork)
./pmbootstrap.py init   # choose vendor=lumen, device=generic-x86_64 or your-laptop-model

./pmbootstrap.py install --android-recovery-zip=no \
                         --no-firewall \
                         --password=yourpassword \
                         --no-sshd

# produce image
./pmbootstrap.py export
# or directly
dd if=out/lumen-*.img of=/dev/sdX bs=4M status=progress
```

## Next concrete steps (order may change)
- Finalize modified pmbootstrap config layout
- Commit first device profile: generic-x86_64
- Build & boot first raw .img on real hardware or qemu
- Measure image size & decompression time
- Decide default DE / WM
- Start writing first real custom packages (lumen-firstboot, lumen-theme, etc.)
- M5 does not boot yet because literally nothing has been compiled.
- This milestone is about getting the foundations right before the first successful x86_64 boot happens.