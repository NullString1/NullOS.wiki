# Recovery

System recovery and rollback procedures for NullOS.

## Overview

NixOS provides powerful recovery capabilities through generations, allowing you to roll back changes or recover from a broken system.

---

## Boot Menu Recovery

### Selecting Previous Generation

1. **Reboot system**
2. **Access GRUB menu** (press any key during boot)
3. **Select "NixOS - All configurations"**
4. **Choose a previous generation**
5. **Boot into that generation**

Your system will boot with the older configuration.

---

## Making Rollback Permanent

After booting into an old generation:

```bash
# Make it the default
sudo nixos-rebuild switch --rollback

# Or switch to specific generation
sudo nix-env --switch-generation 42 --profile /nix/var/nix/profiles/system
sudo /nix/var/nix/profiles/system/bin/switch-to-configuration switch
```

---

## Viewing Generations

### List System Generations

```bash
sudo nix-env --list-generations --profile /nix/var/nix/profiles/system
```

Output:
```
  42   2026-01-01 10:30:15
  43   2026-01-05 14:22:10
  44   2026-01-10 09:15:33   (current)
```

### List Home Manager Generations

```bash
home-manager generations
```

---

## Recovery from Live USB

### When System Won't Boot

1. **Boot from NixOS live USB**

2. **Mount system partitions:**
```bash
sudo mount /dev/nvme0n1p2 /mnt
sudo mount /dev/nvme0n1p1 /mnt/boot
```

3. **Enter system:**
```bash
sudo nixos-enter --root /mnt
```

4. **Rollback or fix:**
```bash
nixos-rebuild switch --rollback
# Or edit configuration and rebuild
```

5. **Reboot:**
```bash
exit
reboot
```

---

## Fixing Broken Configuration

### Configuration Won't Build

1. **Identify the error:**
```bash
sudo nixos-rebuild switch --flake .#hostname --show-trace
```

2. **Check recent changes:**
```bash
git log --oneline -10
git diff HEAD~1
```

3. **Revert changes:**
```bash
git revert HEAD
# Or
git reset --hard HEAD~1
```

4. **Rebuild:**
```bash
sudo nixos-rebuild switch --flake .#hostname
```

### System Builds But Won't Boot

1. **Boot into previous generation from GRUB**

2. **Check what changed:**
```bash
nix-diff \
  /nix/var/nix/profiles/system-42-link \
  /nix/var/nix/profiles/system-43-link
```

3. **Fix and rebuild:**
```bash
# Edit configuration
sudo nixos-rebuild switch --flake .#hostname
```

---

## Recovering Lost Files

### From Restic Backup

```bash
# List available backups
sudo restic -r sftp:server:/backups snapshots

# Find file
sudo restic -r sftp:server:/backups ls latest | grep filename

# Restore file
sudo restic -r sftp:server:/backups restore latest \
  --target /tmp/restore \
  --include /path/to/file
```

### From Git History

```bash
# Find deleted file
git log --all --full-history -- path/to/file

# Restore from commit
git checkout commit-hash -- path/to/file
```

---

## Password Recovery

### Reset User Password

From live USB:

```bash
# Mount and enter system
sudo mount /dev/sdXn /mnt
sudo mount /dev/sdXm /mnt/boot
sudo nixos-enter --root /mnt

# Reset password
passwd username

# Exit and reboot
exit
reboot
```

### Root Password

Same procedure as user password:

```bash
passwd root
```

---

## Disk Issues

### Root Partition Full

1. **Boot into recovery**

2. **Clean up:**
```bash
# Remove old generations
sudo nix-collect-garbage -d

# Optimize store
sudo nix-store --optimise

# Remove unused packages
sudo nix-store --gc
```

3. **Check space:**
```bash
df -h /
```

### Corrupted Nix Store

```bash
# Verify store
sudo nix-store --verify --check-contents

# Repair
sudo nix-store --verify --check-contents --repair
```

---

## Boot Loader Issues

### GRUB Not Showing

```bash
# From live USB, mount and enter
sudo nixos-enter --root /mnt

# Reinstall GRUB
sudo nixos-rebuild switch

# Or manually
sudo grub-install /dev/sdX
sudo nixos-rebuild switch
```

### systemd-boot Issues

```bash
# Reinstall bootloader
bootctl install
```

---

## Network Recovery

### No Network After Boot

```bash
# Check interface
ip link

# Bring up interface
sudo ip link set ens33 up

# Get DHCP
sudo dhcpcd ens33

# Or use NetworkManager
sudo systemctl restart NetworkManager
```

---

## Database Recovery

### Generation Database

NixOS keeps metadata about generations:

```bash
# Rebuild database
sudo nix-store --verify

# Check for corruption
sudo nix-store --verify --check-contents
```

---

## Emergency Shell

### Accessing Emergency Shell

1. **Add to kernel parameters:** `systemd.unit=emergency.target`

2. **Or at GRUB:** Press 'e', add to linux line

3. **Boot** - drops to root shell

4. **Make fixes**

5. **Continue boot:**
```bash
systemctl default
```

---

## Reinstallation (Last Resort)

### Preserving Data

1. **Backup home directory**
2. **Save NixOS configuration**
3. **Note installed packages**

### Clean Reinstall

```bash
# From live USB
# Format partitions
sudo mkfs.ext4 /dev/sdXn
sudo mkfs.fat -F 32 /dev/sdXm

# Mount
sudo mount /dev/sdXn /mnt
sudo mkdir -p /mnt/boot
sudo mount /dev/sdXm /mnt/boot

# Restore config
# ... copy NixOS config to /mnt/etc/nixos

# Install
sudo nixos-install

# Restore home
# ... restore from backup
```

---

## Prevention

### Regular Backups

- Enable automated Restic backups
- Test restores monthly
- Keep configuration in Git

### Configuration Management

```bash
# Before big changes
git add .
git commit -m "Working config before X change"

# Test changes
sudo nixos-rebuild test --flake .#hostname

# If successful, make permanent
sudo nixos-rebuild switch --flake .#hostname
```

### Keep Old Generations

```bash
# Don't delete all generations
sudo nix-collect-garbage --delete-older-than 30d
```

---

## Recovery Checklist

When system breaks:

- [ ] Can you boot into previous generation?
- [ ] Do you have a live USB ready?
- [ ] Is your NixOS config in Git?
- [ ] Do you have recent backups?
- [ ] Can you access emergency shell?
- [ ] Do you know your disk partition layout?

---

## Emergency Preparation

### Create Recovery USB

```bash
# Download NixOS ISO
wget https://channels.nixos.org/nixos-unstable/latest-nixos-minimal-x86_64-linux.iso

# Write to USB
sudo dd if=nixos.iso of=/dev/sdX bs=4M status=progress
```

### Document Your System

Keep notes on:
- Partition layout
- Encryption setup
- Network configuration
- Hardware details

### Save Configuration

```bash
# Backup config regularly
rsync -av /etc/nixos/ /mnt/backup/nixos-config/

# Or use Git
cd ~/NullOS
git add .
git commit -m "Current working config"
git push
```

---

## Next Steps

- [[Backup]] - Automated backup setup
- [[Troubleshooting]] - Common issues
- [[Installation]] - Fresh install guide
