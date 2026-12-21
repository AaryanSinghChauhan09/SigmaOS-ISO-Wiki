# SigmaOS-ISO

The bootable SigmaOS system: an Arch-based live ISO with a pre-configured
Hyprland desktop, plus the installer and release pipeline.
This is the repository that produces the downloadable `.iso`.

SigmaOS is **not** a custom-kernel project - it ships the stock Arch Linux
kernel and official Arch packages (`pacman`).

## What you get

- Live Hyprland (Wayland) desktop, autologin as `liveuser`
- Waybar status bar, Rofi launcher, foot terminal, hyprlock
- 3 tested themes: catppuccin, tokyo-night, gruvbox (`sigmaos-theme`)
- `sigmaos-doctor` - one-command health check (session, network, audio, disk, updates)
- `sigmaos-welcome` - first-login cheatsheet
- `sigmaos-install` - installer (dry-run by default; destructive steps are guarded)
- Boots via BIOS (syslinux) **and** UEFI (systemd-boot)

## Live session credentials

- **user:** `liveuser` - **password:** `sigmaos`
- `liveuser` is in `wheel`; `sudo` uses the same password.
- `root` is locked in the live image. `sigmaos-install` prompts for new
  credentials on install.

## Download

Releases: <https://github.com/AaryanSinghChauhan09/SigmaOS-ISO/releases>

The ISO is published as split parts (`*.part00`, `*.part01`, ...) to stay under
GitHub's 2 GiB asset limit. Reassemble and verify:

```bash
cat sigmaos-desktop-*.iso.part* > sigmaos-desktop.iso
sha256sum -c sigmaos-desktop-*.iso.sha256   # or .parts.sha256 for the parts
```

Site download page: <https://aaryansinghchauhan09.github.io/Sigma/download.html>

## Requirements

- x86_64 CPU, 4 GiB RAM (8 GiB recommended), ~10 GiB free disk for install
- UEFI or legacy BIOS boot
- For VMs: QEMU/KVM or any mainstream hypervisor works

## Build

Requires Docker **or** an Arch Linux host with `archiso`.

```bash
# Validate the profile only (any host):
scripts/build_archiso.sh --validate-only

# Build via Docker (works on Ubuntu/Debian hosts):
scripts/build_archiso.sh --docker

# Build natively on Arch Linux:
sudo scripts/build_archiso.sh --native
```

Output: `out/sigmaos-desktop-<date>-x86_64.iso`. The build fails if the ISO is
missing, suspiciously small, or not a readable ISO9660 image.

The ISO is produced by `mkarchiso` (archiso), which writes a hybrid
MBR/GPT El Torito image with the EFI system partition appended as a GPT
partition - the same mechanism official Arch ISOs use.

## Verification

```bash
# Direct kernel/initramfs boot test (fast, bypasses firmware):
bash scripts/ci/qemu_iso_boot.sh out/*.iso

# Real firmware boot test - SeaBIOS + OVMF, requires kernel markers on
# the serial console (boot entries include console=ttyS0):
bash scripts/ci/qemu_firmware_boot.sh out/*.iso both
```

Both run in CI on every ISO build. A release is only published after these
pass.

Manual QEMU test:

```bash
qemu-system-x86_64 -m 4G -enable-kvm -cdrom out/*.iso
# UEFI: add OVMF pflash drives and -boot d (see qemu_firmware_boot.sh)
```

## Release artifacts & provenance

Rolling builds publish split ISO parts (`*.iso.NN.part`, GitHub's 2 GiB
asset limit) plus checksums. Reassemble with
`SigmaOS-ISO/scripts/reassemble-iso.sh <dir-or-iso-path>` from the repo.

Each build also ships provenance assets:

- `package-inventory.tsv` — every `packages.x86_64` entry resolved
  against the live Arch repos at build time (name, version, license,
  repository).
- `build-metadata.txt` — source commit, build timestamp, workflow run,
  and the UTC time the Arch repos were synced.
- `*.sha256` / `*.parts.sha256` — checksums for the ISO and its parts.
- `*.iso.sig` — detached GPG signature when the release signing key is
  configured.

**Reproducibility:** builds are *not* bit-for-bit reproducible today —
Arch is a rolling distro and mirror/package state changes between
builds. Provenance is provided via the metadata above instead of
reproducible-build claims.

## Debian edition (trixie)

SigmaOS also ships a **Debian 13 (trixie)** live image built with
`live-build`, targeting the `trixie-sigmaos` apt overlay — the same
desktop experience on a Debian userland instead of Arch.

- **Build:** `SigmaOS-ISO/scripts/build_debian_live.sh` (needs Docker or a
  `debian:trixie-slim` host; `SIGMAOS_DEBIAN_SNAPSHOT` pins the archive
  snapshot, `SIGMAOS_DEB_REPO_URL` adds the SigmaOS overlay suite).
- **Output:** `sigmaos-debian-amd64.hybrid.iso`, published as split
  parts on the `sigmaos-debian-rolling` release with checksums.
- **Installer:** Debian `debian-installer` with a shipped preseed
  (`SigmaOS-ISO/iso/debian-live/config/includes.installer/preseed.cfg`) — guided
  LVM, `sigmaos` user, trixie mirror. Unattended install is covered by
  `SigmaOS-ISO/scripts/ci/qemu_debian_install_e2e.sh` in CI.
- **Verify:** `SigmaOS-ISO/scripts/verify_debian_live_contents.sh`,
  `SigmaOS-ISO/scripts/verify_debian_installer_preseed.sh`,
  `SigmaOS-ISO/scripts/ci/qemu_debian_live_boot.sh`.

## Repository layout

- `SigmaOS-ISO/iso/archiso/` - archiso profile (packages, bootloader entries, airootfs)
- `iso_root/` - legacy installer bits, not consumed by the build
- `SigmaOS-ISO/scripts/` - build, signing, reassembly, CI helpers, package inventory
- `installer/` - experimental prototypes, quarantined (not shipped)
- Canonical installer: `SigmaOS-ISO/iso/archiso/airootfs/usr/local/bin/sigmaos-install`

## Compatibility matrix

| Platform | Status |
|---|---|
| BIOS boot (SeaBIOS, syslinux) | Verified in QEMU |
| UEFI boot (OVMF/EDK2, systemd-boot) | Verified in QEMU (2026.11.24+) |
| `dd`-written USB | Supported (hybrid ISO) |
| Secure Boot | `*-secureboot.iso` variant signed per build; enrol `SigmaOS-SecureBoot-CA.crt` once. Enforcement on real hardware untested |
| NVIDIA GPUs | Experimental - untested |
| aarch64 / ARM | Not supported (x86_64 only) |

## Known issues

- Releases before `sigmaos-desktop-2026.11.24-uefi` have a broken UEFI
  boot path - use BIOS mode or upgrade to the 2026.11.24 release.
- Full OS installation (`sigmaos-install --destructive`) is experimental;
  the dry-run and disk-safety paths are CI-tested, end-to-end install is
  not yet verified.
- Snapshot/rollback is implemented (btrfs subvolumes + pacman hooks +
  `sigmaos-snapshot`) and covered by the installer E2E test; treat as
  best-effort until a full E2E run is published green.

## Recovery

- **Bad theme/config:** `sigmaos-theme reset` restores defaults (backs up
  current config first); `sigmaos-doctor` (SUPER+/) diagnoses session,
  network, audio, disk, and update problems.
- **Boot problems:** boot the ISO in a VM first; the live session needs no
  installation. Serial console (`console=ttyS0`) shows kernel logs.
- **Failed updates:** boot the previous known-good environment; package
  state can be inspected with `pacman -Q` / `journalctl -b -p err`.

## Security features

SigmaOS includes security hardening beyond the baseline Arch Linux:

- **AppArmor**: Enabled in enforcement mode by default
- **Firewall**: `nftables` default-deny inbound (`/etc/nftables.conf`), enabled by `sigmaos-install` and in the live session
- **Kernel hardening**: ASLR, ptrace restrictions, network hardening, unprivileged BPF disabled
- **Audit logging**: `auditd` pre-installed for security event logging
- **Update checks**: Daily notify-only timer (`sigmaos-arch-update --check --notify`) — packages are never installed unattended; run `sigmaos-update` for full `pacman -Syu`
- **Package signing**: Required repository signatures (`SigLevel = Required DatabaseOptional`) for Arch and `repo.sigmaos`
- **Mirror ranking**: Automatic mirror ranking via `reflector` with weekly updates

## System recovery

SigmaOS provides advanced recovery features:

- **BTRFS snapshots**: Automatic snapshots before and after pacman transactions
- **Rollback utility**: `sigmaos-snapshot rollback` for easy system rollback
- **BTRFS optimizations**: zstd:3 compression, SSD detection with TRIM, async discard
- **Additional subvolume**: `@var_tmp` for better tmp directory isolation

## Package management

SigmaOS uses standard Arch package management with enhancements:

- **Baseline**: Standard `pacman` and official Arch repositories
- **Signed packages**: Repository signatures required (`SigLevel = Required DatabaseOptional`)
- **Keyring**: `archlinux-keyring` included for package verification
- **Mirrors**: Geo-DNS mirror with fallback list, automatic ranking via `reflector`
- **Parallel downloads**: 5 parallel downloads by default
- **Space checking**: `CheckSpace` enabled to prevent full-disk failures

## Desktop features

The live session includes a pre-configured Hyprland desktop:

- **Compositor**: Hyprland with Wayland
- **Status bar**: Waybar with app menu launcher and media player integration
- **Launcher**: Rofi for application launching
- **Terminal**: foot terminal with enhanced zsh configuration
- **Shell**: Enhanced zsh with history, completion, aliases, zoxide, fzf
- **Theme**: Starship prompt with SigmaOS color palette
- **Themes**: 3 tested themes (catppuccin, tokyo-night, gruvbox) via `sigmaos-theme`
- **Audio**: PipeWire, WirePlumber, Bluetooth support
- **Media**: Screenshot/recording tools, display tools

## Wiki pages

- **[Installation](Installation.md)** — flashing, live session, `sigmaos-install` options
- **[Updates & Rollback](Updates-and-Rollback.md)** — full-upgrade policy, btrfs snapshots, recovery
- **[Security](Security.md)** — defaults, reporting, key lifecycle
- **[Package Management](Package-Management.md)** — pacman, `repo.sigmaos`, AUR helpers
- **[Hardware Matrix](Hardware.md)** — tested platforms and support claims
- **[Changelog](Changelog.md)** — rolling-release notes and verified milestones

## Support status

- **Verified:** BIOS + UEFI boot in QEMU, live Hyprland session, MVP tools
  present in the shipped image, installer dry-run safety in QEMU.
- **Experimental:** installer end-to-end install in VM, Secure Boot signing
  (needs enrolled keys), snapshot/rollback features, NVIDIA hardware.

Report issues: <https://github.com/AaryanSinghChauhan09/SigmaOS-ISO/issues>

## Links

- [Repository](https://github.com/AaryanSinghChauhan09/SigmaOS-ISO)
- [SigmaOS project](https://github.com/AaryanSinghChauhan09/Sigma)
