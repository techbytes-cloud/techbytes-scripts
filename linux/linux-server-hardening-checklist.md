# Linux Server Hardening Checklist (Ubuntu & Debian): 20 Practical Steps

Commands and config from our guide: **[Linux Server Hardening Checklist (Ubuntu & Debian): 20 Practical Steps](https://techbytes.cloud/linux-server-hardening-checklist/)**.
The guide explains when and why to run each one. Read it before running anything on a production system.

## 1. Install all updates

```bash
sudo apt update && sudo apt full-upgrade -y
```

## 2. Turn on automatic security updates

```bash
sudo apt install unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
```

## 4. Create a named admin user and use sudo

```bash
sudo adduser alex
sudo usermod -aG sudo alex
```

## 5. Remove unused accounts and check for empty passwords

```bash
awk -F: '$3 >= 1000 {print $1}' /etc/passwd
sudo awk -F: '($2 == "") {print $1}' /etc/shadow
```

## 7. Use SSH keys instead of passwords

```text
ssh-keygen -t ed25519
ssh-copy-id alex@your-server
```

## 8. Harden the SSH configuration

```text
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
LoginGraceTime 30
X11Forwarding no
AllowUsers alex
```

```bash
sudo sshd -t
sudo systemctl reload ssh
```

## 10. Turn on UFW with default deny

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow OpenSSH
sudo ufw enable
sudo ufw status verbose
```

## 11. Block repeated login attempts with Fail2ban

```bash
sudo apt install fail2ban
sudo systemctl enable --now fail2ban
sudo fail2ban-client status sshd
```

## 12. Find out what's listening

```bash
sudo ss -tulpn
```

## 13. Remove or disable unneeded services

```bash
systemctl list-unit-files --state=enabled
sudo systemctl disable --now <service>
sudo apt purge <package>
```

## 14. Harden kernel network settings

```text
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.default.rp_filter = 1
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.accept_redirects = 0
net.ipv6.conf.all.accept_redirects = 0
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.all.accept_source_route = 0
net.ipv4.tcp_syncookies = 1
net.ipv4.icmp_echo_ignore_broadcasts = 1
kernel.kptr_restrict = 2
kernel.dmesg_restrict = 1
```

## 15. Keep AppArmor enabled

```bash
sudo aa-status
```

## 16. Check permissions on sensitive files

```bash
ls -l /etc/shadow /etc/ssh/sshd_config
sudo find / -xdev -type f -perm -0002 2>/dev/null
```

## 20. Audit with Lynis, and keep tested backups

```bash
sudo apt install lynis
sudo lynis audit system
```

---
Source: [https://techbytes.cloud/linux-server-hardening-checklist/](https://techbytes.cloud/linux-server-hardening-checklist/) - TechBytes, tested IT how-tos.

New how-to videos every week: [subscribe to TechBytes on YouTube](https://www.youtube.com/@techbytes-cloud?sub_confirmation=1).
