# 03: KVM/libvirt and the isolated lab network

**Date:** 2026-11-29
**Goal:** Turn the server into a VM host with a network that vulnerable VMs can't escape from.

## 1. Confirm hardware virtualization

```bash
sudo apt install -y cpu-checker && kvm-ok
```

Expected: `KVM acceleration can be used`. (If not, check the BIOS virtualization setting.)

## 2. Install KVM and libvirt

```bash
sudo apt install -y qemu-system-x86 libvirt-daemon-system libvirt-clients virtinst
sudo usermod -aG libvirt,kvm $USER
echo 'export LIBVIRT_DEFAULT_URI=qemu:///system' >> ~/.bashrc
```

- Adding my user to `libvirt`/`kvm` lets me manage VMs without `sudo`.
- `LIBVIRT_DEFAULT_URI` makes `virsh` manage the **system** VMs instead of a separate per-user session.

Log out and back in for the group change to apply.

## 3. Verify

```bash
virsh list --all        # empty table, no errors
virsh net-list --all    # "default" network, active
```

## 4. Create the isolated `lab` network

Config file: [`../configs/lab-net.xml`](../configs/lab-net.xml)

```xml
<network>
  <name>lab</name>
  <bridge name="virbr-lab"/>
  <ip address="10.10.10.1" netmask="255.255.255.0">
    <dhcp><range start="10.10.10.100" end="10.10.10.200"/></dhcp>
  </ip>
</network>
```

**Why it's isolated:** there is no `<forward>` element, so libvirt does no NAT or routing for this network. VMs on it can talk to each other and the host only.

```bash
virsh net-define ~/lab-net.xml
virsh net-start lab
virsh net-autostart lab
virsh net-list --all
```

Result:

| Name | State | Autostart |
|---|---|---|
| default | active | yes |
| lab | active | yes |

## Network roles

| Network | Subnet | Internet? | Used for |
|---|---|---|---|
| `default` | 192.168.122.0/24 (NAT) | Yes | VMs that need updates/tools (Kali) |
| `lab` | 10.10.10.0/24 | **No** | Attack traffic; vulnerable targets live **only** here |

**Rule:** never attach a deliberately vulnerable VM to `default`.

## Problems and fixes

| Problem | Fix |
|---|---|
| `Unable to locate package libvert-clients` | Typo: the package is `libvirt-clients`. Copy/paste commands instead of retyping (right-click to paste in Windows Terminal). |
