# Apokolips OS

**Ideas become something real.**

Apokolips OS is a hybrid operating-system project with two independently developed editions:

- **Apokolips Core** — an original x86_64 operating-system kernel and boot chain, developed milestone by milestone.
- **Apokolips Desktop** — a practical Debian-based desktop edition with Apokolips branding and a lightweight XFCE environment.

## Project status

The repository already contains an original legacy-BIOS Stage 1/Stage 2 boot path, bounded BIOS E820 memory-map discovery, raw-image layout checks, and a QEMU/SeaBIOS smoke test. The recorded QEMU test passed; VirtualBox testing is still pending. No production kernel or desktop environment is claimed to exist in Apokolips Core yet.

The first hybrid desktop ISO is built independently from the custom Core bootloader. This avoids presenting a Linux-based live system as the original kernel.

## Editions

| Edition | Base | Purpose |
|---|---|---|
| Core Preview | Original Apokolips code | Kernel and bootloader research |
| Desktop Preview | Debian Live + XFCE | Usable PC and VirtualBox desktop |

## Build the Desktop ISO

The reproducible CI build is defined in [`.github/workflows/desktop-iso.yml`](.github/workflows/desktop-iso.yml). Its profile lives in `desktop/live-build/`.

The ISO is intended for amd64 PCs and VirtualBox. The first build is a live preview, not an installer and not yet a release certified for physical hardware.

## Repository map

- `bootloader/bios/` — existing original BIOS boot stages
- `tools/` and `tests/` — image builder and bootloader verification
- `desktop/live-build/` — Linux-based desktop ISO profile
- `docs/` — architecture, setup, and verification records
- `.github/workflows/` — automated builds and tests

## Safety

Test experimental Core images in a disposable VirtualBox VM first. Do not write experimental images to a physical disk. Back up important data before testing any operating-system installer or USB image.

## License

License and redistribution notices for the included Debian packages and firmware must be reviewed before public binary releases.
