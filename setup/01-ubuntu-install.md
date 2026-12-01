# 01: Ubuntu Server install

**Date:** 2026-11-29
**Goal:** Replace the preinstalled Windows on the OptiPlex with a headless Ubuntu Server that I manage over SSH.

## 1. Create the install USB (on my Windows laptop)

1. Downloaded the Ubuntu Server LTS ISO from ubuntu.com/download/server (~3 GB).
2. Downloaded **Rufus** (portable) from https://rufus.ie.
3. Rufus settings:
   - Device: USB stick (4 GB+; everything on it gets erased)
   - Boot selection: the Ubuntu ISO
   - Partition scheme: **GPT**, target system **UEFI**
   - When prompted: **ISO Image mode (Recommended)**

## 2. BIOS settings (Dell, press F2 at boot)

| Setting | Location | Value | Why |
|---|---|---|---|
| Virtualization | Virtualization Support | Enabled | Required for KVM |
| VT for Direct I/O | Virtualization Support | Enabled | Device passthrough later |
| SATA Operation | System Configuration | AHCI | Dell ships "RAID On", which can hide the disk from Linux |

Secure Boot was left **on**; Ubuntu supports it.

## 3. Install (F12 at boot → USB under UEFI Boot)

Key choices in the installer:

- **Network:** wired Ethernet, got an address via DHCP
- **Storage:** use entire disk, LVM enabled
  - ⚠️ By default Ubuntu sizes the root logical volume (`ubuntu-lv`) to only part of the disk. Edited it to use the **maximum size**.
- **Hostname:** `homelab01`
- **SSH:** installed OpenSSH server, password auth allowed *for now*
- **Featured snaps:** none (Docker etc. will be installed via apt later)

## 4. First boot

```bash
ip a                      # find the server's IP on eno1
```

From the laptop (Windows Terminal):

```bash
ssh <user>@<server-ip>
```

Then updated everything:

```bash
sudo apt update && sudo apt full-upgrade -y
sudo reboot
```

## Result

`df` showed the full ~230 GB root filesystem; 0 pending updates.

## Problems and fixes

| Problem | Fix |
|---|---|
| Started finishing the Windows 11 setup before realizing it wasn't needed | Powered off; the Linux install wipes the drive anyway |
| `Failed to connect to changelogs.ubuntu.com/meta-release-lts` at login | Harmless. That login message is cached from boot, before the network was up. Internet confirmed working (apt works). |
