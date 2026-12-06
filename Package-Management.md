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

Every rolling release ships `package-inventory.tsv` — all 180
`packages.x86_64` entries resolved against the live Arch repos at build
time (name, repo, version, license, description; provides-aliases
annotated). Download it from the release assets.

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
