# How to Install Ubuntu Server 26.04 LTS (Step by Step, with Screenshots)

Commands and config from our guide: **[How to Install Ubuntu Server 26.04 LTS (Step by Step, with Screenshots)](https://techbytes.cloud/install-ubuntu-server-26-04/)**.
The guide explains when and why to run each one. Read it before running anything on a production system.

**Video walkthrough:** [watch this guide on YouTube](https://www.youtube.com/watch?v=-TXBlcUvza0)

## Step 9: Log in and check

```bash
hostnamectl     # OS version, kernel, hostname
ip -br a        # IP addresses
df -h /         # free space on the root file system
```

## Step 10: Connect over SSH

```text
ssh labadmin@192.168.1.100
```

## First things to do

```bash
sudo apt update && sudo apt full-upgrade -y
sudo reboot
```

```bash
sudo apt install -y qemu-guest-agent
```

```bash
sudo lvextend -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
sudo resize2fs /dev/ubuntu-vg/ubuntu-lv
```

---
Source: [https://techbytes.cloud/install-ubuntu-server-26-04/](https://techbytes.cloud/install-ubuntu-server-26-04/) - TechBytes, tested IT how-tos.

New how-to videos every week: [subscribe to TechBytes on YouTube](https://www.youtube.com/@techbytes-cloud?sub_confirmation=1).
