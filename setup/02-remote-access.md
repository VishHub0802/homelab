# 02: Remote access and a stable address

**Date:** 2026-11-29
**Goal:** Manage the server entirely from my laptop, and not break when the server's IP changes.

## Problem

The server's IP comes from the router via DHCP (`dynamic` in `ip a`), so it could change and break my SSH command.

The usual fix is a **DHCP reservation** on the router (bind the server's MAC address to a fixed IP). My router is ISP-provided and the admin login on the sticker had been changed, so I couldn't do this yet.

## Fix: mDNS hostname with Avahi

```bash
sudo apt install -y avahi-daemon
```

Now the server is reachable by name from the laptop:

```bash
ssh <user>@homelab01.local
```

This works no matter what IP the router assigns.

## Notes

- The server's monitor and keyboard can be disconnected; everything is done over SSH.
- Keep a monitor/keyboard handy for emergencies (network broken, BIOS changes).

## To do

- [ ] Get router admin access and add a DHCP reservation for homelab01
- [ ] Set up SSH key authentication, then disable password login