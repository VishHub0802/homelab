# Changelog

## 2026-12-04
- Lab 01 exploitation: rooted the Metasploitable target 3 different ways (1524 bindshell, vsftpd 2.3.4 backdoor manual + Metasploit/Meterpreter)
- Lab 01 detection: analyzed vsftpd.log, netstat, and auth.log on the target; found auth-bypassing backdoors leave no auth-log trace
- Lab 01 remediation table written; Lab 01 marked complete
- Saved log evidence to scans/ (netstat-listening.txt, auth-log-excerpt.txt)

## 2026-11-30
- Downloaded Kali 2026.3 (prebuilt QEMU image) and Metasploitable 2 (converted VMDK → qcow2)
- Created `kali` VM (NICs on `default` + `lab`) and `metasploitable` VM (`lab` only)
- Verified isolation: Metasploitable can't reach the internet; Kali can reach it
- Enabled SSH in Kali; access from laptop via `ssh -J` through homelab01
- Lab 01 recon: full nmap scan (30 open ports), picked top-risk services
- Next: Lab 01 exploitation (bindshell, vsftpd 2.3.4 manual + Metasploit)

## 2026-11-29
- Replaced Windows with Ubuntu Server 26.04 LTS on the OptiPlex 5060 (hostname `homelab01`)
- BIOS: enabled VT-x / VT-d, set SATA to AHCI
- Expanded root LVM volume to the full disk
- SSH access from laptop; installed Avahi so the server is reachable as `homelab01.local`
- Installed KVM/QEMU + libvirt; verified with `kvm-ok`
- Created the isolated `lab` network (10.10.10.0/24, no forwarding), autostart on
- Installed Cockpit + cockpit-machines (web UI on port 9090)
- Next: download Kali + Metasploitable 2, create VMs, start Lab 1
