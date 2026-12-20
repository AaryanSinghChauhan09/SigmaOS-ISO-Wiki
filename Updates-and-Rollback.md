# Updates & Rollback

SigmaOS is an Arch derivative: **pacman/libalpm is the sole package
authority** and Arch is rolling-release.

## Update policy

- **Full upgrades only.** Always `pacman -Syu` (or `sigmaos-update`).
  Partial upgrades (`pacman -S pkg` on a stale system, `pacman -Sy` +
  selective install) are unsupported and can break the system.
- **No unattended installs.** A daily timer runs
  `sigmaos-arch-update --check --notify` — it only notifies. Apply updates
  yourself with `sigmaos-update`.
- `sigmaos-update --security-only` runs a full `pacman -Syu` — Arch has
  no security-only channel, and selective security updates would be a
  partial upgrade.

## Snapshots & rollback (btrfs)

Installs use btrfs with dedicated subvolumes. Pacman hooks
(`05/95-sigmaos-snapshot-*.hook`) take a read-only snapshot before and
after every transaction via `sigmaos-snapshot`:

```bash
sigmaos-snapshot list                 # show recovery points
sigmaos-snapshot create "before-x"    # manual snapshot
sigmaos-snapshot rollback <name>      # restore a snapshot
sigmaos-snapshot clean --keep 10      # retention
```

Snapshots live under `/.snapshots` (subvol `@snapshots`). Roll back from
a live ISO or recovery environment for root-subvolume restores. This is
the chosen recovery design — pacman transactions are bracketed by
snapshots, **not** atomic A/B deployments; do not treat updates as
atomic.

## Debian edition (trixie)

The Debian image follows Debian conventions instead:

- **Full upgrades only:** `sudo apt update && sudo apt full-upgrade`
  (the `sigmaos-apt-*` tools wrap apt/dpkg).
- **`unattended-upgrades` is enabled** (`50sigmaos-unattended-upgrades`)
  for security updates; `needrestart` handles service restarts.
- **Overlay:** `trixie-sigmaos` is a normal apt suite — `apt policy
  sigmaos-base` shows candidate versions once the source is configured.
- **Rollback:** the Debian install uses guided LVM + ext4 (no btrfs
  snapshot hooks like the Arch image). Recovery is via backups or
  reinstall; `apt` keeps a local archive cache for downgrades
  (`/var/cache/apt/archives`).

## Failure behavior

- Interrupted download: pacman resumes next `-Syu`; no state change.
- Hook/transaction failure: pre-transaction snapshot exists; boot the
  ISO and roll back.
- Low disk space: `CheckSpace` is enabled in pacman.conf.
- Bad config/theme: `sigmaos-theme reset`; `sigmaos-doctor` diagnoses.
