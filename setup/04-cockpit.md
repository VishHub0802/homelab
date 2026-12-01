# 04: Cockpit web dashboard

**Date:** 2026-11-29
**Goal:** A browser-based UI for managing the host and opening VM consoles from my Windows laptop (virt-manager doesn't run natively on Windows).

## Install

```bash
sudo apt install -y cockpit cockpit-machines
```

## Access

- URL: `https://homelab01.local:9090`
- Log in with the Ubuntu user account.
- The browser shows a certificate warning because Cockpit uses a self-signed certificate. This is expected on my own server on my own network.
- If a "Limited access" banner appears, click **Turn on administrative access**.

## Verified

Virtual machines page showed **2 networks** (`default`, `lab`) and no VMs yet.

## Useful pages

- **Virtual machines:** create/start/stop VMs, open their consoles in the browser
- **Overview:** CPU, RAM, disk usage
- **Logs:** system journal
- **Software updates:** apt updates from the UI

## Later

- [ ] Replace the self-signed cert, or restrict port 9090 to the LAN with a firewall (ufw)
