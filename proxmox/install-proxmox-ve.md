# How to Install Proxmox VE 9.3: Step-by-Step Guide for Beginners

Commands and config from our guide: **[How to Install Proxmox VE 9.3: Step-by-Step Guide for Beginners](https://techbytes.cloud/install-proxmox-ve/)**.
The guide explains when and why to run each one. Read it before running anything on a production system.

**Video walkthrough:** [watch this guide on YouTube](https://www.youtube.com/watch?v=FqGotnm6lHQ)

## Step 2: Download Proxmox VE 9.3 and make a bootable USB

```powershell
Get-FileHash .\proxmox-ve_9.3-1.iso -Algorithm SHA256
```

```bash
sha256sum proxmox-ve_9.3-1.iso      # macOS: shasum -a 256 proxmox-ve_9.3-1.iso
```

## Write the ISO to a USB stick

```bash
lsblk
sudo dd if=proxmox-ve_9.3-1.iso of=/dev/sdX bs=1M conv=fdatasync status=progress
```

## Screen 7: Summary and install

```text
Welcome to the Proxmox Virtual Environment. Please use your web browser to
configure this server - connect to:

  https://192.168.1.10:8006/
```

## Step 4: Log in to the web interface

```text
https://192.168.1.10:8006
```

## The command-line way

```bash
# Disable the enterprise repository
sed -i 's/^Types:/Enabled: no\nTypes:/' /etc/apt/sources.list.d/pve-enterprise.sources

# Add the no-subscription repository
cat > /etc/apt/sources.list.d/proxmox.sources <<'EOF'
Types: deb
URIs: http://download.proxmox.com/debian/pve
Suites: trixie
Components: pve-no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
EOF

# Update everything
apt update
apt full-upgrade
```

```bash
pveversion
```

## Run the Create VM wizard

```bash
sudo apt update
sudo apt install qemu-guest-agent
sudo systemctl start qemu-guest-agent
```

## Step 7: Create your first container (LXC)

```bash
apt update && apt full-upgrade -y
```

```bash
qm list          # list virtual machines
pct list         # list containers
qm start 100     # start VM 100
pct enter 101    # open a shell inside container 101
```

---
Source: [https://techbytes.cloud/install-proxmox-ve/](https://techbytes.cloud/install-proxmox-ve/) - TechBytes, tested IT how-tos.

New how-to videos every week: [subscribe to TechBytes on YouTube](https://www.youtube.com/@techbytes-cloud?sub_confirmation=1).
