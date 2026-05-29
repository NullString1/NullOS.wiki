# Troubleshooting

Common issues and solutions for NullOS.

## Build Errors

### "error: attribute 'X' missing"

**Problem:** Missing or misspelled variable in configuration.

**Solution:**

1. Check spelling in `machines/{hostname}/default.nix`
2. Ensure all required variables are set
3. Compare with `machines/{hostname}/default.nix.example`

```bash
diff machines/{hostname}/default.nix machines/{hostname}/default.nix.example
```

### "infinite recursion encountered"

**Problem:** Circular dependency in configuration.

**Solution:**

1. Check for self-referencing variables
2. Look for imports that create loops
3. Use `nix-instantiate` to debug:

```bash
nix-instantiate --eval --strict --show-trace
```

### "attribute 'packages' missing"

**Problem:** Incorrect package reference or syntax error.

**Solution:**

Check syntax in package lists:

```nix
# Wrong
environment.systemPackages = with pkgs; 
  vim
  git
];

# Correct
environment.systemPackages = with pkgs; [
  vim
  git
];
```

### "hash mismatch"

**Problem:** Package hash doesn't match expected value.

**Solution:**

1. Update flake:
```bash
nix flake update
```

2. Clear nix store:
```bash
nix-collect-garbage -d
```

3. Rebuild:
```bash
sudo nixos-rebuild switch --flake .#hostname
```

---

## Boot Issues

### Black Screen After Boot

**Possible Causes:**
- NVIDIA driver issues
- Display manager not starting
- Incorrect monitor configuration

**Solutions:**

**1. **Boot to console:**
   - At GRUB, press 'e' on the boot entry
   - Find the line starting with `linux` or `linuxefi`
   - Remove 'quiet' and 'splash' if present
   - Add `nomodeset` to the end of the line
   - Boot with Ctrl+X or F10

2. **Check logs:**
```bash
sudo journalctl -xb
```

3. **Disable NVIDIA temporarily:**
```nix
# In machines/{hostname}/default.nix
useNvidiaPrime = false;
```

4. **Try previous generation:**
   - Select older generation from GRUB menu

### GRUB Not Showing

**Problem:** System boots directly without menu.

**Solution:**

```nix
# In modules/system/boot.nix
boot.loader.timeout = 10;  # Show menu for 10 seconds
```

### Can't Boot Into Older Generation

**Problem:** Old generations not in menu.

**Solution:**

```bash
# List generations
sudo nix-env --list-generations --profile /nix/var/nix/profiles/system

# Set specific generation
sudo nix-env --switch-generation 42 --profile /nix/var/nix/profiles/system
```

---

## Display Issues

### No Display Output

**Solutions:**

1. **Check monitor connection:**
```bash
hyprctl monitors
```

2. **Manual monitor config:**
```nix
# In machines/{hostname}/default.nix
extraMonitorSettings = "
  monitor = eDP-1, 1920x1080@60, 0x0, 1
  ";
```

3. **Reset to auto:**
```nix
extraMonitorSettings = "";
```

### Multi-Monitor Not Working

**Solution:**

Use `nwg-displays` (press F8) or manually:

```bash
# List available outputs
hyprctl monitors

# Test configuration
hyprctl keyword monitor "DP-1,2560x1440@144,0x0,1"
```

Make permanent in `machines/{hostname}/default.nix`:

```nix
extraMonitorSettings = "
  monitor = DP-1, 2560x1440@144, 0x0, 1
  monitor = HDMI-A-1, 1920x1080@60, 2560x0, 1
  ";
```

### Screen Tearing

**Solution:**

```nix
# In home/hyprland/hyprland.nix
general = {
  allow_tearing = false;
};
```

For NVIDIA:

```nix
env = WLR_DRM_NO_ATOMIC,1
```

---

## Hyprland Issues

### Hyprland Won't Start

**Check logs:**

```bash
journalctl --user -u hyprland -f
```

**Common fixes:**

1. **Missing environment variables:**
```nix
# In home/hyprland/env.nix
env = [
  "XDG_CURRENT_DESKTOP,Hyprland"
  "XDG_SESSION_TYPE,wayland"
  "XDG_SESSION_DESKTOP,Hyprland"
];
```

2. **NVIDIA cursor issues:**
```nix
env = [
  "WLR_NO_HARDWARE_CURSORS,1"
];
```

### Keybindings Not Working

**Solutions:**

1. **Check for conflicts:**
```bash
hyprctl binds
```

2. **Verify syntax:**
```nix
# Correct
bind = SUPER, Return, exec, ghostty

# Wrong - missing comma
bind = SUPER Return exec ghostty
```

3. **Reload config:**
```bash
hyprctl reload
```

### Applications Not Launching

**Debug:**

```bash
# Try from terminal
ghostty
firefox

# Check if installed
which ghostty
```

**Fix path:**

```nix
# Ensure apps are in packages
home.packages = with pkgs; [
  ghostty
  firefox
];
```

---

## Audio Issues

### No Sound

**Solutions:**

1. **Check PipeWire:**
```bash
systemctl --user status pipewire
systemctl --user status pipewire-pulse
```

2. **Restart audio:**
```bash
systemctl --user restart pipewire pipewire-pulse
```

3. **Check volume:**
```bash
wpctl status
wpctl set-volume @DEFAULT_AUDIO_SINK@ 50%
```

4. **Select output:**
   - Press `SUPER + M` to open Pavucontrol
   - Check Configuration and Output Devices tabs

### Audio Crackling

**Solution:**

```nix
# In modules/system/audio.nix
services.pipewire.extraConfig.pipewire = {
  "context.properties" = {
    "default.clock.rate" = 48000;
    "default.clock.quantum" = 1024;
    "default.clock.min-quantum" = 512;
  };
};
```

### Bluetooth Audio Issues

**Solutions:**

```bash
# Restart Bluetooth
sudo systemctl restart bluetooth

# Check codec
pactl list | grep bluetooth
```

Enable better codecs:

```nix
hardware.bluetooth = {
  enable = true;
  settings = {
    General = {
      Enable = "Source,Sink,Media,Socket";
    };
  };
};
```

---

## Network Issues

### WiFi Not Working

**Solutions:**

1. **Check interface:**
```bash
ip link
nmcli device status
```

2. **Enable NetworkManager:**
```nix
networking.networkmanager.enable = true;
```

3. **Connect to network:**
```bash
nmcli device wifi list
nmcli device wifi connect "SSID" password "password"
```

### RTL8852CU WiFi Adapter

**Solution:**

```nix
# In machines/{hostname}/default.nix
add_rtl8852cu = true;
```

### VPN Not Connecting

**Tailscale:**

```bash
# Check status
tailscale status

# Reauthenticate
tailscale up
```

**Mullvad:**

```bash
mullvad status
mullvad connect
```

---

## Package Issues

### Package Build Failed

**Solutions:**

1. **Check build log:**
```bash
nix log /nix/store/failed-build-path
```

2. **Update flake:**
```bash
nix flake update
```

3. **Try stable version:**
```nix
environment.systemPackages = [
  pkgs.stable.package-name
];
```

### Package Not Found

**Solutions:**

1. **Search correctly:**
```bash
nix search nixpkgs package-name
```

2. **Check if unfree:**
```nix
# Should already be enabled
nixpkgs.config.allowUnfree = true;
```

3. **Use correct attribute:**
```bash
# Find exact name
nix search nixpkgs --json "package" | jq
```

---

## Home Manager Issues

### "collision between X and Y"

**Problem:** Two packages provide the same file.

**Solution:**

Use priority or overlay:

```nix
home.packages = [
  (pkgs.package1.overrideAttrs (old: {
    meta = old.meta // { priority = 1; };
  }))
  pkgs.package2
];
```

### Home Manager Config Not Applying

**Solutions:**

1. **Rebuild home-manager:**
```bash
home-manager switch --flake .
```

2. **Check for errors:**
```bash
home-manager switch --flake . --show-trace
```

3. **Restart user services:**
```bash
systemctl --user daemon-reload
```

---

## Performance Issues

### Slow Boot

**Check boot time:**

```bash
systemd-analyze
systemd-analyze blame
```

**Solutions:**

1. **Disable unnecessary services:**
```nix
services.unnecessary-service.enable = false;
```

2. **Optimize nix:**
```nix
nix.settings = {
  auto-optimise-store = true;
  max-jobs = "auto";
};
```

### High CPU Usage

**Check processes:**

```bash
btop
htop
```

**Common culprits:**

1. **Baloo indexer (KDE):**
```nix
services.baloo.enable = false;
```

2. **Update services:**
```bash
systemctl list-units --type=service --state=running
```

### High Memory Usage

**Check usage:**

```bash
free -h
btop
```

**Solutions:**

1. **Increase swap:**
```nix
swapDevices = [{
  device = "/swapfile";
  size = 16384;  # 16GB
}];
```

2. **Disable memory-hungry services**

---

## Git Issues

### Git Not Configured

**Solution:**

```nix
# In machines/{hostname}/default.nix
gitUsername = "Your Name";
gitEmail = "you@email.com";
```

Or manually:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@email.com"
```

### SSH Keys for GitHub

**Generate key:**

```bash
nix-shell -p openssh --run "ssh-keygen -t ed25519 -C 'your@email.com'"
```

**Add to GitHub:**

```bash
cat ~/.ssh/id_ed25519.pub
# Copy output to GitHub Settings → SSH Keys
```

**Test:**

```bash
ssh -T git@github.com
```

---

## Nix-Specific Issues

### "experimental features not enabled"

**Solution:**

Should already be enabled in NullOS, but verify:

```nix
# In flake.nix or configuration.nix
nix.settings.experimental-features = [ "nix-command" "flakes" ];
```

### Disk Space Full

**Clean up:**

```bash
# Remove old generations
sudo nix-collect-garbage -d

# Optimize store
nix-store --optimise

# Check space
df -h /nix/store
```

### Slow Nix Operations

**Solutions:**

1. **Parallelize builds:**
```nix
nix.settings.max-jobs = "auto";
nix.settings.cores = 4;
```

2. **Use binary cache:**
```nix
nix.settings.substituters = [
  "https://cache.nixos.org"
  "https://nix-community.cachix.org"
];
```

---

## File System Issues

### /tmp Full

**Solution:**

```nix
boot.tmp = {
  useTmpfs = true;
  tmpfsSize = "50%";  # Increase size
};
```

### Permission Denied

**Common fixes:**

```bash
# For user files
chmod +x file.sh

# For system files (be careful!)
sudo chmod +x /path/to/file
```

**For Nix store (DO NOT MODIFY):**
Nix store is read-only by design. Rebuild instead.

---

## Recovery Procedures

### System Won't Boot

1. **Boot from NixOS live USB**
2. **Mount partitions:**
```bash
sudo mount /dev/sdXn /mnt
sudo mount /dev/sdXm /mnt/boot
```

3. **Chroot:**
```bash
sudo nixos-enter
```

4. **Rollback or rebuild:**
```bash
# List generations
nix-env --list-generations --profile /nix/var/nix/profiles/system

# Switch to old generation
nix-env --switch-generation 42 --profile /nix/var/nix/profiles/system
```

### Lost Password

**From live USB:**

```bash
sudo mount /dev/sdXn /mnt
sudo nixos-enter
passwd username
```

### Corrupted Nix Store

**Verify store:**

```bash
nix-store --verify --check-contents
```

**Repair:**

```bash
nix-store --verify --check-contents --repair
```

---

## Getting Help

### Check Logs

**System logs:**

```bash
journalctl -xe
journalctl -b  # Current boot
journalctl -u service-name
```

**User services:**

```bash
journalctl --user -xe
```

**Hyprland logs:**

```bash
cat ~/.cache/hyprland/hyprland.log
```

### Debug Mode

**Verbose rebuild:**

```bash
sudo nixos-rebuild switch --flake .#hostname --show-trace
```

**Nix debug:**

```bash
nix develop --debugger
```

### Community Resources

- **NixOS Discourse:** <https://discourse.nixos.org>
- **NixOS Wiki:** <https://nixos.wiki>
- **Hyprland Discord:** <https://discord.gg/hyprland>
- **r/NixOS:** <https://reddit.com/r/nixos>
- **Matrix:** #nixos:matrix.org

### Reporting Issues

When asking for help, include:

1. **NixOS version:**
```bash
nixos-version
```

2. **Relevant config snippet**

3. **Error message:**
```bash
# Full error output
sudo nixos-rebuild switch --flake .#hostname 2>&1 | tee error.log
```

4. **Logs:**
```bash
journalctl -xe > journal.log
```

---

## Preventive Measures

### Regular Maintenance

```bash
# Weekly: Update flake
nix flake update

# Weekly: Garbage collect old generations
sudo nix-collect-garbage -d

# Monthly: Optimize store
nix-store --optimise

# Before big changes: Commit to git
git add .
git commit -m "Working config before changes"
```

### Backup Strategy

1. **Git repository** - Version control your config
2. **Restic backups** - Automated backups configured
3. **Keep old generations** - Don't delete all immediately

### Testing Changes

```bash
# Build only (don't activate)
sudo nixos-rebuild build --flake .#hostname

# Test (temporary, reverts on reboot)
sudo nixos-rebuild test --flake .#hostname

# Switch (permanent)
sudo nixos-rebuild switch --flake .#hostname
```

---

## Advanced Debugging

### Trace Evaluation

```bash
nix-instantiate --eval --strict --show-trace '<nixpkgs/nixos>' -A config.system.build.toplevel
```

### Build with Debug

```bash
nix build --keep-failed --show-trace
```

### Check Derivation

```bash
nix derivation show .#nixosConfigurations.hostname.config.system.build.toplevel
```

---

## Quick Fixes Checklist

When something breaks:

- [ ] Check recent changes (git log)
- [ ] Review error message carefully
- [ ] Check system logs (journalctl)
- [ ] Try rebuilding (sudo nixos-rebuild switch)
- [ ] Reboot
- [ ] Boot into previous generation
- [ ] Check NixOS wiki/discourse for similar issues
- [ ] Ask in community channels

---

## Next Steps

- [[File Structure]] - Understanding configuration layout
- [[Variables Reference]] - Configuration variables
- [[Recovery]] - Advanced recovery procedures
- [[Customization Guide]] - Avoiding issues while customizing
