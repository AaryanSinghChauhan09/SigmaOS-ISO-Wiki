# Changelog

SigmaOS-ISO ships on a **rolling release channel** (`sigmaos-rolling`):
each CI build publishes a dated ISO rebuilt against the current Arch
repositories. There are no fixed version tags; per-build provenance
(source commit, Arch repo sync time, package inventory) is published as
release assets — see `build-metadata.txt` and `package-inventory.tsv`.

## Rolling — 2026-12

### Added
- Default-deny nftables firewall (`/etc/nftables.conf`, `nftables.service`)
  enabled in the live session and installed systems; verified in
  `sigmaos-doctor` and installer e2e.
- `sigmaos-snapshot` btrfs snapshot/rollback, exercised end-to-end in
  QEMU (create → mutate → rollback → verify).
- `package-inventory.tsv` release asset: every `packages.x86_64` entry
  resolved against live Arch repos (name, version, license, repo).
- `build-metadata.txt` release asset: source commit, build timestamp,
  and Arch repository sync time for each rolling build.
- Installer e2e asserts a full `pacman -Syu` on the installed system in
  addition to install/boot/rollback.
- Detached GPG ISO signature step (active when `SIGMAOS_GPG_KEY_FILE`
  is configured).
- Secure-Boot-signed ISO variant + `SigmaOS-SecureBoot-CA.crt` enrolment
  cert on rolling releases.
- Desktop-distro parity pass: `earlyoom` (pre-OOM intervention),
  weekly `sigmaos-paccache` timer (keeps last 3 package versions),
  `systemd-timesyncd` (clock sync — previously absent), `logrotate.timer`,
  `sof-firmware`, `plocate`, `fprintd`, `bolt`, `fwupd`, `avahi`+`nss-mdns`
  (`.local` resolution), NM openvpn plugin, `modemmanager` (WWAN),
  `lm_sensors`, `libappindicator-gtk3`, `baobab`, `gnome-disk-utility`,
  `nvme-cli`, `inxi`, and hardware diagnostics (`pciutils`, `usbutils`,
  `dmidecode`, `lsof`). Package manifest now at 200 entries.

### Fixed
- `pacman-key --add` trust gap: sigmaos repo key is now lsign'd at ISO
  build and seeded trusted in `sigmaos-repo-keyring`, so `SigLevel =
  Required` installs succeed.
- `sigmaos-repo-add`/`sigmaos-repo-remove` rewritten as real
  `pacman-contrib` wrappers with signed `repo.db` and embedded package
  signatures.
- Partial-upgrade path removed: `sigmaos-arch-update --security-only`
  replaced by full `pacman -Syu`; `sigmaos-auto-update.timer` is
  notify-only.
- Mirrorlist refreshed via reflector is now carried into installed
  systems; `[sigmaos]` repo block preserved on install.
- pacstrap-time reflector call pinned to `--protocol https` and the
  installed mirrorlist filtered to http(s) — fixes `pacman -Syu`
  failing on `rsync://` mirrors (installer-e2e run 47647210597).
- `networkmanager-wwan` removed (not an Arch package); WWAN comes via
  `modemmanager`.
- `HoldPkg`/`IgnorePkg` pins removed from shipped `pacman.conf`.

### Verified (QEMU, OVMF)
- ISO boot → live Hyprland (BIOS + UEFI).
- Full `sigmaos-install` on blank disk → first boot → snapshot →
  rollback → marker verification (installer-e2e run 47632936384).

### Build 2026.12.06 (rolling, commit f00108c)
- First rolling ISO carrying `build-metadata.txt` (source commit, build
  UTC, Arch repo sync UTC) alongside `package-inventory.tsv` (180
  packages, 0 missing) — artifact provenance fully published.
- Installer e2e extended with a `pacman -Syu` assertion on the
  installed system (run 47647210597).

## [0.1.0] - 2026-12-02

### Added
- Initial SigmaOS SigmaOS-ISO component
