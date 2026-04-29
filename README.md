# MSI MAG X570S Tomahawk Max WiFi - BIOS Update Guide

> Step-by-step guide for updating the BIOS on the **MSI MAG X570S Tomahawk Max WiFi** motherboard using **M-FLASH**, performed on a Proxmox VE homelab host.

## Overview

| Detail | Value |
|---|---|
| **Motherboard** | MSI MAG X570S Tomahawk Max WiFi |
| **BIOS Vendor** | American Megatrends International (AMI) |
| **Previous Version** | 1.00 (Release Date: 07/06/2021) |
| **Updated Version** | 1.D1 / 7D54v1D1 (Release Date: 09/19/2025) |
| **BIOS ROM Size** | 32 MB |
| **Update Method** | MSI M-FLASH (via FAT32 USB drive) |
| **Host OS** | Proxmox VE 8.x (Debian-based) |

## Prerequisites

- USB flash drive (formatted as **FAT32**)
- Downloaded BIOS file from [MSI Support](https://www.msi.com/Motherboard/MAG-X570S-TOMAHAWK-MAX-WIFI/support)
- All virtual machines and containers **stopped** before rebooting
- Physical or IPMI console access to the host

## Procedure

### Step 1 - Download the BIOS

1. Visit the MSI support page for the MAG X570S Tomahawk Max WiFi.
2. Download the latest BIOS ZIP file (`7D54v1D1.zip`, ~19 MB).

### Step 2 - Prepare the USB Drive

1. Insert a USB drive into the Proxmox host.
2. Identify the USB device (e.g., `/dev/sde`).
3. Create a single FAT32 partition and format it:

```bash
# Wipe existing partition table
wipefs -a /dev/sde

# Create a new DOS partition table with a single FAT32 partition
echo -e "o\nn\np\n1\n\n\nt\nc\nw" | fdisk /dev/sde

# Format as FAT32
mkfs.vfat -F 32 /dev/sde1
```

4. Mount the USB and extract the BIOS file:

```bash
mkdir -p /mnt/usb
mount /dev/sde1 /mnt/usb
wget -O /tmp/7D54v1D1.zip "https://download.msi.com/bos_exe/mb/7D54v1D1.zip"
unzip /tmp/7D54v1D1.zip -d /mnt/usb/
sync && umount /mnt/usb
```

The extracted files include:
- `E7D54AMS.1D1` - The BIOS image (~32 MB)
- `7D54v1a.txt` - Release notes

### Step 3 - Stop All VMs and Containers

Before rebooting, gracefully shut down all workloads:

```bash
# List running VMs and CTs
qm list
pct list

# Stop all running VMs and CTs
qm stop 205        # e.g., ollama-gpu
pct stop 130        # e.g., ad-server
```

### Step 4 - Reboot into BIOS / M-FLASH

1. Reboot the host into firmware setup:

```bash
systemctl reboot --firmware-setup
```

2. In the BIOS setup, navigate to **M-FLASH**.
3. Select the USB drive and choose the `E7D54AMS.1D1` BIOS file.
4. Confirm and start the flash process. **Do not power off during the update.**
5. The system will reboot automatically after the update completes.

### Step 5 - Verify Critical BIOS Settings

After the update, re-enter BIOS and verify:

| Setting | Expected Value |
|---|---|
| SVM Mode | Enabled |
| IOMMU | Enabled |
| Above 4G Memory / Decoding | Enabled |
| Re-Size BAR Support | Disabled |

### Step 6 - Verify from the OS

After booting back into Proxmox, confirm the update:

```bash
# Check BIOS version
dmidecode -t bios | head -20
# Expected: Version: 1.D1, Release Date: 09/19/2025

# Verify IOMMU
cat /proc/cmdline
# Should contain: amd_iommu=on iommu=pt

# Verify IOMMU groups exist
ls /sys/kernel/iommu_groups/

# Verify SVM (AMD-V)
grep -i svm /proc/cpuinfo | head -1
# Should show 'svm' in flags

# Verify Above 4G Decoding (GPU BAR above 4 GB boundary)
lspci -vvv -s 01:00.0 | grep -i "memory\|bar\|resize"
```

## Post-Update Checklist

- [x] BIOS updated from 1.00 to 1.D1
- [x] SVM (AMD-V) enabled
- [x] IOMMU enabled
- [x] IOMMU groups populated (groups 1-16+)
- [x] Above 4G Memory enabled
- [x] Re-Size BAR disabled
- [x] All VMs and containers restarted successfully

## Blog Post

A companion blog post with screenshots is available on **[Network ThinkTank](https://networkthinktank.blog)**.

## License

This project is part of the [NetworkThinkTank-Labs](https://github.com/NetworkThinkTank-Labs) organization.
