# Apokolips OS — Windows Development Setup

The host development machine is Windows 11. Keep the first builds in GitHub Actions so the local laptop does not need to perform a large Debian Live build.

## Recommended tools

- Git for Windows
- Visual Studio Code
- Oracle VirtualBox
- Ubuntu 24.04 LTS under WSL2 (optional for local Linux builds)
- NASM and Python 3 for the existing BIOS bootloader tools
- QEMU for local BIOS smoke tests (optional)

## Enable WSL2 (PowerShell as Administrator)

```powershell
wsl --install -d Ubuntu-24.04
```

Restart if Windows requests it, launch Ubuntu, and create the Linux username.

## Ubuntu toolchain

```bash
sudo apt update
sudo apt install -y git nasm python3 python3-venv make gcc qemu-system-x86
```

Clone the repository:

```bash
git clone https://github.com/lakindusathsara44-bit/Apokolips-OS.git
cd Apokolips-OS
```

Run the existing BIOS bootloader checks:

```bash
mkdir -p build
nasm -f bin bootloader/bios/stage1/boot.asm -o build/stage1.bin
nasm -f bin bootloader/bios/stage2/stage2.asm -o build/stage2.bin
python3 tools/build_bl1_image.py
python3 -m unittest discover -s tests -v
```

For the complete Debian Live ISO build, prefer the GitHub Actions workflow initially. Building live images inside WSL2 can require additional mount and privilege configuration; use a dedicated Ubuntu VM if the local build environment becomes troublesome.

## VirtualBox test profile

Create a new VM named **Apokolips OS Preview**:

- Type: Linux
- Version: Debian (64-bit)
- RAM: 2048 MB initially; increase to 3072 MB if available
- CPUs: 2
- Disk: 20 GB dynamically allocated (only needed for later installation tests)
- Display: VMSVGA, 64 MB video memory
- Network: NAT
- Optical Drive: attach the generated ISO

Test both:
1. System → Motherboard → Enable EFI **off** (BIOS test).
2. Enable EFI **on** (UEFI test).

Use a disposable VM. Do not attach host physical disks or select raw-disk access. The first Desktop ISO is a live preview and does not install to the virtual disk.

## Obtain the ISO

After the GitHub Actions workflow succeeds:
1. Open the repository's Actions tab.
2. Open the successful **Apokolips Desktop ISO** run.
3. Download the `apokolips-desktop-preview-amd64` artifact.
4. Extract the ZIP and attach `live-image-amd64.hybrid.iso` to VirtualBox.

A successful CI build is not proof of VirtualBox or physical-hardware compatibility; record those runtime tests separately.
