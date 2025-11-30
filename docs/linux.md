# 🐧 Linux Administration

[← Back to Main](../README.md)

## Table of Contents
- [File Operations](#file-operations)
- [Process Management](#process-management)
- [Networking](#networking)
- [System Information](#system-information)
- [User Management](#user-management)
- [Disk Management](#disk-management)

---

## File Operations

### Find Files

```bash
# Find by name
find /path -name "*.log"

# Find and delete (older than 7 days)
find /var/log -name "*.log" -mtime +7 -delete

# Find large files (>100MB)
find /path -type f -size +100M

# Find and execute
find /path -name "*.txt" -exec grep -l "pattern" {} \;

# Find recently modified
find /path -mmin -60  # Modified in last 60 minutes
```

### Grep & Text Processing

```bash
# Recursive search
grep -r "ERROR" /var/log/

# With line numbers
grep -n "pattern" file.txt

# Multiple patterns
grep -E "error|fail|critical" file.log

# Invert match
grep -v "DEBUG" file.log

# Search compressed files
zgrep "pattern" file.log.gz
```

### Disk Usage

```bash
# Human-readable disk usage
df -h

# Directory size
du -sh /path/*

# Top 10 largest directories
du -sh * | sort -hr | head -10

# Interactive disk usage
ncdu /path
```

### Archive & Compression

```bash
# Create tar.gz
tar -czvf archive.tar.gz /path/

# Extract tar.gz
tar -xzvf archive.tar.gz

# Create zip
zip -r archive.zip /path/

# Extract zip
unzip archive.zip
```

---

## Process Management

### View Processes

```bash
# All processes
ps aux

# Process tree
ps -ef --forest

# Filter by name
ps aux | grep nginx

# Real-time monitoring
top -c
htop
```

### Kill Processes

```bash
# By PID
kill -9 <PID>

# By name
pkill -f "process_name"
killall nginx

# Graceful stop
kill -SIGTERM <PID>
```

### Background Jobs

```bash
# Run in background
command &

# Persistent background (survives logout)
nohup command > output.log 2>&1 &

# View jobs
jobs

# Bring to foreground
fg %1

# Send to background
bg %1
```

### Systemd

```bash
# Service management
systemctl start nginx
systemctl stop nginx
systemctl restart nginx
systemctl status nginx

# Enable/disable at boot
systemctl enable nginx
systemctl disable nginx

# View logs
journalctl -u nginx -f
journalctl -u nginx --since "1 hour ago"

# Reload systemd
systemctl daemon-reload
```

---

## Networking

### Check Ports

```bash
# List listening ports
ss -tulpn
netstat -tulpn  # Legacy

# Check specific port
ss -tulpn | grep :8080
lsof -i :8080
```

### Connectivity

```bash
# Ping
ping -c 4 google.com

# Traceroute
traceroute google.com
mtr google.com  # Better traceroute

# DNS lookup
dig example.com
dig +short example.com
nslookup example.com
host example.com

# HTTP request
curl -I https://example.com  # Headers only
curl -v https://example.com  # Verbose
wget -qO- https://example.com
```

### TCP Testing

```bash
# Test port connectivity
nc -zv host 80
nc -zv host 443

# Listen on port
nc -l 8080
```

### Firewall (UFW)

```bash
# Enable/disable
ufw enable
ufw disable

# Allow/deny
ufw allow 22/tcp
ufw allow 80,443/tcp
ufw deny from 192.168.1.100

# Status
ufw status numbered

# Delete rule
ufw delete 1
```

### Firewall (iptables)

```bash
# List rules
iptables -L -n -v

# Allow port
iptables -A INPUT -p tcp --dport 80 -j ACCEPT

# Block IP
iptables -A INPUT -s 192.168.1.100 -j DROP

# Save rules
iptables-save > /etc/iptables/rules.v4
```

---

## System Information

```bash
# System info
uname -a
hostnamectl
cat /etc/os-release

# CPU info
lscpu
cat /proc/cpuinfo | grep "model name" | head -1

# Memory info
free -h
cat /proc/meminfo

# Uptime & load
uptime
w

# Kernel messages
dmesg | tail
```

---

## User Management

```bash
# Create user
useradd -m -s /bin/bash username
adduser username  # Interactive

# Add to groups
usermod -aG sudo username
usermod -aG docker username

# Set password
passwd username

# Delete user
userdel -r username

# Switch user
su - username
sudo -u username command
```

### SSH

```bash
# Generate key
ssh-keygen -t ed25519 -C "email@example.com"

# Copy key to server
ssh-copy-id user@host

# SSH config (~/.ssh/config)
Host prod
    HostName 192.168.1.100
    User deploy
    IdentityFile ~/.ssh/prod_key
```

---

## Disk Management

```bash
# List disks
lsblk
fdisk -l

# Mount
mount /dev/sdb1 /mnt/data
umount /mnt/data

# Check filesystem
fsck /dev/sdb1

# Create filesystem
mkfs.ext4 /dev/sdb1
```

### /etc/fstab

```
# Device         Mount Point    Type    Options         Dump  Pass
/dev/sdb1        /mnt/data      ext4    defaults        0     2
UUID=xxx         /mnt/backup    xfs     defaults,nofail 0     2
```

---

[← Back to Main](../README.md) | [Previous: Ansible](ansible.md) | [Next: Git →](git.md)
