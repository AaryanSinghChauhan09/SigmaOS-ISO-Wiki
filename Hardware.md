# Hardware Matrix

Support claims match this register — not package presence. QEMU rows
prove the boot/install path in CI; physical rows are added as hardware
is tested (firmware mode, GPU, kernel, session, result).

| Platform | Firmware | GPU | Test | Result |
|---|---|---|---|---|
| QEMU (TCG) | BIOS + UEFI | virtual | ISO boot → live Hyprland render | Pass (CI) |
| QEMU (TCG) | UEFI | virtual | `sigmaos-install --dry-run` disk safety | Pass (CI) |
| QEMU (TCG) | UEFI | virtual | Full install + first boot + snapshot rollback | Pass (installer-e2e, 2026-12-06) |
| Physical hardware | — | — | — | Untested — experimental until verified |

## Known-untested areas

- Secure Boot **enforcement** on enrolled hardware (signed variant is
  built + signature-verified in CI; no SB-policy boot test yet).
- NVIDIA and hybrid graphics (`mesa`/`vulkan-icd-loader`/`lib32-*` ship;
  no hardware validation).
- LUKS unlock at boot on real TPMs (`tpm2-tools` ships; untested).
- Suspend/resume, multi-monitor, HiDPI, Bluetooth audio.
- aarch64/ARM — not supported (x86_64 only).

To add a row: install from the rolling ISO on the hardware, record
firmware mode / GPU / `uname -r` / session / result, and open a PR or
issue with the outcome.
