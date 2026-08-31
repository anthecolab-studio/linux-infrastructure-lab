# SER9 Proxmox VE build

Host: SER9, Beelink SER9 MAX, Ryzen AI 7 350, 32 GB
Built: 2026-08-17
Role: primary lab host, 24/7

## Installed version

Proxmox VE 9.2-1, x86_64 ISO installer, released 2026-05-21.
SHA256 4e88fe416df9b527624a175f24c9aa07c714d3332afb1ee3dbf3879573ef2c6c
Verified on download and again after the USB write.

## Firmware settings

| Setting | Value |
|---|---|
| Secure Boot | Disabled |
| Fast Boot | Disabled |
| SVM Mode | Auto, resolves to enabled |
| IOMMU | Auto |
| Boot mode | UEFI |

Note: SVM Mode and SVM Lock appeared greyed out on first entry into
firmware setup. Both became selectable after a reboot. The greyed
state was a display condition, not a locked setting. Do not reset
CMOS on this symptom.

## Storage

| Device | Model | Serial | Role |
|---|---|---|---|
| nvme0n1 | Kingston SNV3S1000G | 50026B76879719BC | Boot disk, pve VG |
| nvme1n1 | CT100 CT1000E100SSD8 | 2547EAD0FC01 | vmdata thin pool |

Device node ordering is not stable across firmware updates. Identify
by serial:

    lsblk -o NAME,SIZE,MODEL,SERIAL,TYPE,MOUNTPOINTS

### Boot disk layout, ext4 install

VG pve, created by the installer:

| LV | Size | Purpose |
|---|---|---|
| root | 96G | Host OS, ext4 |
| swap | 8G | Swap |
| data | 793.8G | local-lvm thin pool |

### Second NVMe

The CT100 shipped with the machine and carried the factory Windows
partitions. Wiped from the Disks panel, then converted to a single
thin pool named vmdata.

Verify with:

    pvesm status
    vgs
    lvs -o +segtype

Expect local, local-lvm and vmdata active, and a thin-pool segtype in
the vmdata VG.

## Repositories

Enterprise repository disabled. No-subscription repository added.
The "no valid subscription" dialog at login is cosmetic and remains.

Update with:

    apt update && apt dist-upgrade

Check whether a reboot is needed by comparing the running kernel to
the installed kernels:

    uname -r
    dpkg -l | grep -E '^ii +proxmox-kernel-[0-9]'

## Access

Web UI: https://192.168.0.42:8006/
Realm: Linux PAM standard authentication, user root
The certificate is self-signed by the host's own CA. The browser
warning is expected.
