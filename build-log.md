# TinyCoreLinux NAS Server: Build Log

## Milestone 1: Core OS Expansion
The default piCore image flashed to less than 100MB. To prevent storage bottlenecks, the root partition was expanded to utilize the full 8GB SD card.

**Commands Executed:**
- "sudo fdisk -u /dev/mmcblk0" (Deleted and recreated partition 2 boundary)
- "sudo reboot"
- "sudo resize2fs /dev/mmcblk0p2" (Stretched filesystem to fill the boundary)