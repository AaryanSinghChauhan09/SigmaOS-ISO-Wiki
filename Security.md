# Security

## Defaults shipped

| Area | Default |
|---|---|
| Firewall | `nftables` — inbound default-deny, outbound allow, established/related + loopback + ICMP permitted (`/etc/nftables.conf`) |
| Login | tty1 autologin (one-step desktop); SDDM opt-in via `SIGMAOS_DM=sddm` |
| Bluetooth | `bluetoothd` enabled (desktop default); `systemctl disable --now bluetooth` to opt out |
| Printing | CUPS not enabled by default |
| Telemetry | None — no phone-home or analytics |
| MAC | AppArmor enforcement, auditd pre-installed, kernel hardening |
| Clock sync | `systemd-timesyncd` enabled — required for TLS/update checks |
| Local network | `avahi-daemon` enabled for `.local` mDNS resolution; disable if unneeded |
| Log rotation | `logrotate.timer` enabled; weekly `sigmaos-paccache` keeps last 3 package versions |
| OOM | `earlyoom` terminates the hungriest process before full-session OOM |

## Package & repo trust

- Arch repos: `SigLevel = Required DatabaseOptional`, `archlinux-keyring`.
- `repo.sigmaos` overlay: packages **and** db/files signed; key
  `5D84 C58B A312 2A43 7E37 D03A 88FE 92B1 F887 1302`
  ("SigmaOS Repo Signing Key"). Enrolled via `sigmaos-repo-keyring`,
  which imports + lsigns the key and appends the `[sigmaos]` pacman.conf
  block. Lifecycle/rotation/revocation: see
  `docs/KEY-LIFECYCLE.md` in SigmaOS-repo.
- Debian edition: `trixie`/`trixie-updates`/`trixie-backports` from
  deb.debian.org plus the `trixie-sigmaos` suite from the signed
  `SigmaOS-pkgs-deb` overlay (`APT::Get::AllowInsecureRepositories`
  is not set — apt's standard signature verification applies).
- ISO: sha256 checksums + split-part checksums on every release; detached
  GPG `*.iso.sig` when the release signing secret is configured;
  `*-secureboot.iso` variant signed for Secure Boot.

## Reporting

Do **not** open public issues for vulnerabilities — use GitHub Security
Advisories on SigmaOS-ISO (see `SECURITY.md`). Acknowledged within 72h,
triaged within 7 days.

## Verifying artifacts

```bash
sha256sum -c sigmaos-desktop-*.iso.sha256
# parts: sha256sum -c sigmaos-desktop-*.iso.parts.sha256
gpg --verify sigmaos-desktop-*.iso.sig sigmaos-desktop-*.iso   # when .sig published
pacman-key --fingerprint sigmaos@sigmaos.local                # expect 5D84…1302
```
