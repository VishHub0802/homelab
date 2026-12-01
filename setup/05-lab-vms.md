# 05: Lab VMs (Kali + Metasploitable 2)

**Date:** 2026-11-30
**Goal:** Create the attacker (Kali) and target (Metasploitable 2) VMs and confirm the target is isolated.

## 1. Download Kali (prebuilt QEMU image)

VM disks live in `/var/lib/libvirt/images` (root-only, so everything there needs `sudo`).

```bash
sudo apt install -y 7zip unzip
cd /var/lib/libvirt/images
KALI=$(curl -s https://cdimage.kali.org/current/ | grep -o 'kali-linux-[0-9.]*-qemu-amd64\.7z' | head -1)
sudo wget https://cdimage.kali.org/current/$KALI
sudo 7z x $KALI
sudo rm $KALI
```

![Kali image extracted](img/05-kali-image-extracted.png)

## 2. Download Metasploitable 2 and convert to qcow2

```bash
sudo wget -O metasploitable.zip "https://sourceforge.net/projects/metasploitable/files/Metasploitable2/metasploitable-linux-2.0.0.zip/download"
file metasploitable.zip          # must say "Zip archive data"
sudo unzip metasploitable.zip
sudo qemu-img convert -O qcow2 Metasploitable2-Linux/Metasploitable.vmdk metasploitable2.qcow2
sudo rm -r metasploitable.zip Metasploitable2-Linux
```

![Both disk images](img/05-vm-disk-images.png)

## 3. Create the VMs

**Kali:** two NICs: `default` (internet for updates) + `lab` (reaches the target).

```bash
sudo virt-install --name kali --memory 4096 --vcpus 2 \
  --disk path=/var/lib/libvirt/images/kali-linux-2026.3-qemu-amd64.qcow2 \
  --import --osinfo debian12 \
  --network network=default --network network=lab \
  --graphics vnc --noautoconsole
```

**Metasploitable:** `lab` network **only**. Uses SATA + e1000 because its 2008-era kernel predates virtio.

```bash
sudo virt-install --name metasploitable --memory 1024 --vcpus 1 \
  --disk path=/var/lib/libvirt/images/metasploitable2.qcow2,bus=sata \
  --import --osinfo ubuntu8.04 \
  --network network=lab,model=e1000 \
  --graphics vnc --noautoconsole
```

![Both VMs running](img/05-vms-running.png)

## 4. Verify isolation

```bash
virsh net-dhcp-leases lab      # lab IPs for each VM
```

| Test | Expected | Result |
|---|---|---|
| Metasploitable → `ping 8.8.8.8` | fail | `Network is unreachable` ✅ |
| Kali → `ping <metasploitable>` | succeed | 3/3 replies, <1.1 ms ✅ |

Screenshots: [`../labs/lab01-kali-vs-metasploitable/img/`](../labs/lab01-kali-vs-metasploitable/img/)

## 5. Working with Kali from the laptop

The Cockpit console doesn't support copy/paste, so I SSH into Kali, jumping through homelab01:

```bash
# inside Kali, once:
sudo systemctl enable --now ssh

# from the laptop:
ssh -J <user>@homelab01.local kali@<kali-eth0-ip>
scp -J <user>@homelab01.local kali@<kali-eth0-ip>:~/lab01/<file> .
```

Kali's eth0 IP: `virsh domifaddr kali` on homelab01. Kali's SSH is only reachable through homelab01 (it sits behind libvirt's NAT), so this doesn't expose it to the home network.

Also changed Kali's default `kali/kali` password with `passwd`.

## Useful VM commands

```bash
virsh list --all
virsh start kali
virsh shutdown kali
virsh destroy metasploitable   # force off (Metasploitable sometimes ignores shutdown)
```

## Problems and fixes

| Problem | Fix |
|---|---|
| `ls: Permission denied` in `/var/lib/libvirt/images` | Folder is root-only by design; use `sudo ls -lh` |
| Couldn't copy scan output out of the Cockpit console | SSH into Kali with `ssh -J` instead; copy/paste works in Windows Terminal |
| `scp` failed: `Name or service not known` | Left the placeholder `192.168.122.x` in the command; got the real IP with `virsh domifaddr kali` |
| `scp` needs the VM running | `virsh start kali` first |
