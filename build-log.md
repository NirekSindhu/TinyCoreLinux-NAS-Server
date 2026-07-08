# TinyCoreLinux NAS Server: Build Log

## Milestone 1: Core OS Expansion
The default piCore image flashed to less than 100MB. To prevent storage bottlenecks, the root partition was expanded to utilize the full 8GB SD card.

**Commands Executed:**
- `sudo fdisk -u /dev/mmcblk0` (Deleted and recreated partition 2 boundary)
- `sudo reboot`
- `sudo resize2fs /dev/mmcblk0p2` (Stretched filesystem to fill the boundary)

## Milestone 2: Storage Node Provisioning (Sandbox Phase)
To ensure data integrity and validate the mounting process, a USB flash drive was utilized as a temporary sandbox environment before deploying the primary 512GB drive. The drive was formatted to the Linux-native ext4 filesystem to bypass FAT32 limitations (4GB file size cap) and mounted to a permanent directory.

**Commands Executed:**
- `sudo mkfs.ext4 /dev/sda1` (Wiped FAT32 and formatted to ext4)
- `sudo mkdir -p /mnt/storage` (Created the persistent doorway for the drive)
- `sudo mount /dev/sda1 /mnt/storage` (Linked the physical drive to the directory)
- `df -h` (Verified successful mount and block capacity)