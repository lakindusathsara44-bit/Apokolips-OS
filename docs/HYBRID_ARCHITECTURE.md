# Apokolips OS — Hybrid Architecture

## Goal

Maintain two distinct but related editions under one project name. They share product identity and future application design, but they do not share a boot chain or kernel.

## Edition A: Apokolips Core

This is the original operating-system research track.

Current verified foundation:
- Original 512-byte BIOS Stage 1.
- Original BIOS Stage 2 with bounded E820 memory-map discovery.
- A deterministic 34-sector raw disk image builder.
- Static tests and a QEMU/SeaBIOS runtime smoke test.

Known gaps:
- VirtualBox BIOS boot acceptance is still pending.
- The reserved manifest sector is not yet fully validated.
- E820 normalization, physical memory allocation, kernel loading, A20/GDT/page tables, long-mode entry, and a versioned kernel hand-off are not complete.
- No custom kernel or graphical desktop is currently claimed.

Next Core sequence:
1. Complete manifest validation and negative tests.
2. Normalize and validate the E820 map.
3. Define a versioned boot-information ABI.
4. Load a minimal kernel payload safely.
5. Enter x86_64 long mode and validate the hand-off.
6. Add memory management, interrupts, drivers, and a graphical stack as separate milestones.

Do not skip the validation gates or merge untested bootloader changes into the default branch.

## Edition B: Apokolips Desktop

This is the practical Linux-based edition. The first preview uses Debian Live (Trixie), amd64, and XFCE to keep the desktop comparatively light for older PCs.

The build profile is in `desktop/live-build/`. GitHub Actions builds a hybrid ISO with BIOS and EFI boot support and publishes it as a workflow artifact.

This live ISO is a usable preview environment. It is not the custom Apokolips Core kernel and the initial profile does not include a disk installer.

## Why two independent boot paths?

The custom Core is an educational and engineering project. A Linux-based desktop can provide a useful daily-use environment much earlier. Keeping the builds separate avoids misleading users about which kernel they are running and prevents the practical desktop from blocking kernel development.

## Acceptance gates

### Desktop ISO
- GitHub Actions build completes successfully.
- ISO file exists and has a SHA-256 checksum.
- ISO boots in VirtualBox using BIOS.
- ISO boots in VirtualBox using EFI.
- XFCE session, keyboard, mouse, and network are checked.
- Hardware compatibility is tested separately before any physical-PC release.

### Core
- Existing static and QEMU tests remain green.
- VirtualBox BIOS test is recorded.
- Each subsequent boot milestone has positive and negative tests.
- No physical disk write is part of the automated test workflow.
