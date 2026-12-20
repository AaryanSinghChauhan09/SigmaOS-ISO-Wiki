# Package Management

## Authority model

pacman/libalpm is the **sole** authority for host packages. SigmaOS adds a
small signed overlay (`repo.sigmaos`) and ships thin `sigmaos-*` wrapper
tools — it does not fork or shadow Arch packages.

## Repositories

- **Arch official** (core/extra/multilib): authoritative; mirrorlist
  refreshed by `reflector`.
- **`repo.sigmaos`** (`[sigmaos]`, stable; unstable branch exists):
  SigmaOS-authored packages only (`sigmaos-base` meta-package,
  `sigmaos-repo-keyring`, `sigmaos-calamares`). `SigLevel = Required
  DatabaseOptional`. Enabled automatically by `sigmaos-repo-keyring`.

## Provenance

Every rolling release ships `package-inventory.tsv` — all 200
`packages.x86_64` entries resolved against the live Arch repos at build
time (name, repo, version, license, description; provides-aliases
annotated). Download it from the release assets.

## Debian edition (trixie)

On the Debian image the authority is **apt/dpkg**, not pacman:

- **Debian archive:** trixie + updates/Backports-style components with
  `non-free`/`non-free-firmware`/`contrib` enabled; `unattended-upgrades`
  and `needrestart` ship in the image.
- **`trixie-sigmaos` overlay:** a signed apt repository built by
  `SigmaOS-pkgs-deb` (reprepro layout, suite `trixie-sigmaos`) carrying
  `sigmaos-*` `.deb` packages. Enabled when the ISO is built with
  `SIGMAOS_DEB_REPO_URL`; `sigmaos-debian-extras.service` installs
  `sigmaos-base` on first boot once the source exists.
- **Local `.deb` tooling:** `sigmaos-dpkg`, `sigmaos-reprepro`, and the
  `sigmaos-apt-*` family (`apt`, `apt-get`, `apt-cache`, `apt-mark`,
  `apt-ftparchive`, …) provide Debian-parity package management.

## AUR

Helpers shipped: `sigma-aur`, `sigmaos-yay`, `sigmaos-aurutils`,
`sigmaos-makepkg`. They run `makepkg`/`pacman` **as your user** and keep
pacman's confirmation prompts — PKGBUILDs are never run as root. Review
diffs before confirming, as with any AUR helper.

## Useful wrappers

`sigmaos-pacman`, `sigmaos-pacsearch`, `sigmaos-pkgfile`,
`sigmaos-checkupdates`, `sigmaos-paccache`, `sigmaos-pacdiff`,
`sigmaos-namcap`, `sigmaos-repo-add`/`sigmaos-repo-remove` (local repo
tooling, signs + embeds sigs).
