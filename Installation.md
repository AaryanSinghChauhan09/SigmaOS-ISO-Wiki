# Installation

## Flash the ISO

Download `sigmaos-desktop-*-x86_64.iso.*.part` assets from the
[sigmaos-rolling release](https://github.com/AaryanSinghChauhan09/SigmaOS-ISO/releases),
reassemble, verify, and write to USB:

```bash
cat sigmaos-desktop-*.iso.part* > sigmaos-desktop.iso
sha256sum -c sigmaos-desktop-*.iso.sha256
# or verify parts: sha256sum -c sigmaos-desktop-*.iso.parts.sha256
sudo dd if=sigmaos-desktop.iso of=/dev/sdX bs=4M status=progress oflag=sync
```

`dd`-written USB is supported (hybrid ISO). Secure Boot users should use
the `*-secureboot.iso` variant and enrol `SigmaOS-SecureBoot-CA.crt` once.

## Live session

Boot the ISO — no installation required. Autologin lands on the Hyprland
desktop as `liveuser` (password `sigmaos`; `sudo` uses the same).

- **BIOS:** syslinux path — verified in QEMU.
- **UEFI:** systemd-boot path — verified in QEMU (2026.11.24+).
- Serial console: add `console=ttyS0` to kernel cmdline for logs.

## Install to disk

```bash
sigmaos-install            # interactive, dry-run first by default
sigmaos-install --dry-run  # show the plan, touch nothing
```

The installer (`iso/archiso/airootfs/usr/local/bin/sigmaos-install` in the
source tree) offers:

- Disk selection with enumeration and safety checks (rejects mounted/
  ambiguous targets; dry-run is the default).
- Btrfs layout: `@`, `@home`, `@snapshots`, `@var_log`, `@var_tmp`
  subvolumes; optional LUKS2 full-disk encryption.
- Bootloader: systemd-boot (UEFI) or GRUB (BIOS/UEFI), microcode initramfs.
- Session choice: Hyprland (default), Sway, Plasma; display manager
  `none` (tty1 autologin, default) or `sddm` (`SIGMAOS_DM=sddm`).

End-to-end install is CI-tested by `installer-e2e.yml` (QEMU, UEFI,
blank disk, serial-driven prompts, then boots the installed system).
Physical-hardware installs are **experimental** until listed in the
[Hardware Matrix](Hardware.md).

## First boot

- `sigmaos-doctor` (SUPER+/) runs a health check.
- `sigmaos-welcome` shows the cheatsheet.
- `sigmaos-theme` switches between catppuccin / tokyo-night / gruvbox.
