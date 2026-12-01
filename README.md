# Homelab

A self-hosted cybersecurity lab for practicing offensive and defensive security: attacking deliberately vulnerable machines, finding the evidence on the target, and building detections.

## Hardware

| Component | Details |
|---|---|
| Machine | Dell OptiPlex 5060 SFF |
| CPU | Intel Core i5-8500 (6 cores) |
| RAM | 16 GB |
| Storage | ~250 GB SSD |
| Network | 1 GbE wired to home router |

## Software stack

| Layer | Choice | Why |
|---|---|---|
| Host OS | Ubuntu Server 26.04 LTS (headless) | Long-term support, practice administering Linux |
| Hypervisor | KVM / QEMU + libvirt | Native Linux virtualization, industry standard |
| Management | SSH + Cockpit web UI | No monitor/keyboard needed on the server |
| Name resolution | Avahi (mDNS) | Reach the server as `homelab01.local` even if its IP changes |

## Network design

```
Home router (192.168.1.0/24)
   │
   └── homelab01 (Ubuntu Server, KVM host)
          │
          ├── virbr0  "default" network (NAT, has internet)
          │      └── Kali (NIC 1, for updates/tools)
          │
          └── virbr-lab  "lab" network (10.10.10.0/24, ISOLATED, no internet)
                 ├── Kali (NIC 2, attacker)
                 └── Metasploitable 2 (target)
```

The `lab` network has no forwarding to the outside, so vulnerable VMs on it can only reach each other and the host. They can never reach the home network or the internet.

## Contents

- [`setup/`](setup/): how the host was built, step by step
  1. [Ubuntu Server install](setup/01-ubuntu-install.md)
  2. [Remote access](setup/02-remote-access.md)
  3. [KVM and the isolated lab network](setup/03-kvm-and-lab-network.md)
  4. [Cockpit web UI](setup/04-cockpit.md)
  5. [Lab VMs: Kali + Metasploitable 2](setup/05-lab-vms.md)
- [`labs/`](labs/): lab write-ups (recon → exploit → detection → remediation)
  - [Lab 01: Kali vs. Metasploitable 2](labs/lab01-kali-vs-metasploitable/) 🟡 in progress
  - [`TEMPLATE.md`](labs/TEMPLATE.md): template for new labs
- [`configs/`](configs/): config files used in the build
- [`CHANGELOG.md`](CHANGELOG.md): dated log of changes

## Roadmap

- [x] Ubuntu Server install, SSH access
- [x] KVM/libvirt, isolated lab network, Cockpit
- [x] Lab VMs: Kali + Metasploitable 2 on the isolated network
- [ ] Lab 1: Kali vs. Metasploitable 2 (recon done; exploitation next)
- [ ] Media server (Jellyfin in Docker) on the home network
- [ ] pfSense/OPNsense VM as lab firewall
- [ ] Active Directory lab (Windows Server DC + clients)
- [ ] SIEM (Wazuh or Splunk Free) with detections for lab attacks
- [ ] Switch SSH to key-only auth, disable password login
