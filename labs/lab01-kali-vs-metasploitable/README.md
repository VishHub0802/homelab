# Lab 01: Kali vs. Metasploitable 2

**Status:** 🟡 In progress (recon done; exploitation next)
**Date started:** 2026-11-30
**Attacker:** Kali Linux 2026.3 (lab NIC: 10.10.10.172)
**Target:** Metasploitable 2 (10.10.10.159)
**Network:** `lab` (isolated, no internet)

## Objective

Practice the full attack loop on a deliberately vulnerable host: recon → exploitation → finding the evidence on the target → remediation.

## Environment check

Before attacking, confirmed the target can't reach anything outside the lab.

| Test | Result |
|---|---|
| Metasploitable → internet | `Network is unreachable` |
| Kali → Metasploitable | Reachable (0% loss) |

![Isolation test](img/01-isolation-test-metasploitable.png)
![Kali reaches target](img/02-kali-ping-target.png)

## Phase 1: Recon ✅

```bash
sudo nmap 10.10.10.159                                   # quick: top 1,000 ports
sudo nmap -sV -sC -O -p- 10.10.10.159 -oN lab01-full-scan.txt   # full
```

Full output: [`scans/nmap-full-scan.txt`](scans/nmap-full-scan.txt)

**Summary:** 30 open TCP ports, Linux 2.6 kernel, nearly every service years out of date.

### My top 3 highest-risk services

| Port | Service | Why it's dangerous |
|---|---|---|
| 1524/tcp | bindshell ("Metasploitable root shell") | Unauthenticated root shell listening on the network: connect = root |
| 21/tcp | vsftpd 2.3.4 | This release was backdoored in 2011; also allows anonymous FTP login |
| 23/tcp | Telnet | Credentials and sessions sent in plaintext; sniffable on the network |

Note: Telnet is a real risk, but it's conditional (an attacker needs network position *and* a user logging in). The first two give immediate code execution.

### Other notable findings (future labs)

| Port | Service | Issue |
|---|---|---|
| 445 | Samba 3.0.20 | `usermap_script` remote code execution |
| 6667 | UnrealIRCd | Backdoored release |
| 3632 | distccd | Executes commands for anyone |
| 512–514 | rexec / rlogin / rsh | Legacy host-trust remote login |
| 8180 | Tomcat 5.5 | Default manager credentials |
| 2049 | NFS | Possibly exporting the filesystem |
| 25 | Postfix | SSLv2 with export-grade ciphers |
| 445 | SMB | Message signing disabled |

## Phase 2: Exploitation ⏳

Planned:
1. **Bindshell (1524):** `nc 10.10.10.159 1524`
2. **vsftpd 2.3.4 backdoor, by hand:** `USER x:)` on port 21 → shell on port 6200
3. **vsftpd 2.3.4 with Metasploit:** `exploit/unix/ftp/vsftpd_234_backdoor`

## Phase 3: Detection (blue team) ⏳

## Phase 4: Remediation ⏳

## Lessons learned

- Version numbers from `-sV` are the bridge between a scan and known exploits.
- `-oN` to save scans from the start; reproducing results later is a pain.
