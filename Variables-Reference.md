# Variables Reference

Complete reference for all available configuration variables in `variables.nix`.

## Overview

The `variables.nix` file is the central configuration hub for NullOS. It contains high-level settings that customize your system without diving into Nix module details.

**Location:** Root of NullOS directory  
**Template:** `variables.nix.example`  
**Git Status:** Ignored (add to `.gitignore` for privacy)

---

## User Configuration

### `username`

**Type:** String  
**Required:** Yes  
**Example:** `"nullstring"`

Your system username. Used for:
- User account creation
- Home directory path (`/home/${username}`)
- Home Manager configuration
- Git commit author (if not overridden)

```nix
username = "yourusername";
```

### `gitUsername`

**Type:** String  
**Required:** Yes  
**Example:** `"NullString"`

Your Git commit author name.

```nix
gitUsername = "Your Name";
```

### `gitEmail`

**Type:** String  
**Required:** Yes  
**Example:** `"you@example.com"`

Your Git commit email address.

```nix
gitEmail = "you@example.com";
```

### `access-tokens`

**Type:** String
**Required:** No
**Example:** `"github.com=token"`

Git access tokens for authentication (e.g. for Nix private flakes or git operations).

```nix
access-tokens = "github.com=your_token";
```

---

## System Configuration

### `hostname`

**Type:** String  
**Required:** Yes  
**Example:** `"nslapt"` or `"nspc"`

System hostname. Must match the configuration name in `flake.nix`.

**Available Configurations:**
- `nslapt` - Laptop configuration
- `nspc` - Desktop configuration

```nix
hostname = "nslapt";
```

**Note:** When building, use: `sudo nixos-rebuild switch --flake .#nslapt`

### `system`

**Type:** String  
**Required:** Yes  
**Default:** `"x86_64-linux"`

System architecture. Currently only x86_64 Linux is supported.

```nix
system = "x86_64-linux";
```

---

## Localization

### `timeZone`

**Type:** String  
**Required:** Yes  
**Example:** `"Europe/London"` or `"America/New_York"`

System timezone. Find your timezone:

```bash
timedatectl list-timezones | grep -i london
```

```nix
timeZone = "Europe/London";
```

### `locale`

**Type:** String  
**Required:** Yes  
**Example:** `"en_GB.UTF-8"` or `"en_US.UTF-8"`

System locale for language and formatting.

```nix
locale = "en_GB.UTF-8";
```

### `keyboardLayout`

**Type:** String  
**Required:** Yes  
**Example:** `"gb"`, `"us"`, `"de"`, `"fr"`

X11/Wayland keyboard layout.

```nix
keyboardLayout = "gb";
```

### `consoleKeyMap`

**Type:** String  
**Required:** Yes  
**Example:** `"uk"`, `"us"`, `"de"`, `"fr"`

Console (TTY) keyboard layout.

```nix
consoleKeyMap = "uk";
```

---

## Applications

### `terminal`

**Type:** String  
**Required:** Yes  
**Default:** `"ghostty"`

Default terminal emulator executable name.

**Available Options:**
- `"ghostty"` - Modern GPU-accelerated terminal
- `"kitty"` - Fast, feature-rich terminal
- `"alacritty"` - Lightweight GPU terminal

```nix
terminal = "ghostty";
```

### `browser`

**Type:** Package  
**Required:** Yes  
**Example:** `pkgs.brave`, `pkgs.firefox`, `pkgs.chromium`

Default web browser package.

```nix
browser = pkgs.brave;  # or pkgs.firefox, pkgs.chromium, etc.
```

### `enableOpencode`

**Type:** Boolean
**Required:** No
**Default:** `false`

Enable the Opencode AI assistant package.

```nix
enableOpencode = true;
```

### `enableDevMisc`

**Type:** Boolean
**Required:** No
**Default:** `false`

Enable miscellaneous development tools (hex editors, binwalk, cachix, etc.).

```nix
enableDevMisc = true;
```

### `enableBottles`

**Type:** Boolean
**Required:** No
**Default:** `false`

Enable Bottles for managing Windows prefixes/games.

```nix
enableBottles = true;
```

### `enableLutris`

**Type:** Boolean
**Required:** No
**Default:** `false`

Enable Lutris gaming platform.

```nix
enableLutris = true;
```

### `enableSteam`

**Type:** Boolean
**Required:** No
**Default:** `false`

Enable Steam gaming platform.

```nix
enableSteam = true;
```

### `enableFusion360`

**Type:** Boolean
**Required:** No
**Default:** `false`

Enable Autodesk Fusion 360 (via Wine/Script).

```nix
enableFusion360 = true;
```

### `enableLibreOffice`

**Type:** Boolean
**Required:** No
**Default:** `false`

Enable LibreOffice suite.

```nix
enableLibreOffice = true;
```

### `enableFlatpak`

**Type:** Boolean
**Required:** No
**Default:** `false`

Enable Flatpak support.

```nix
enableFlatpak = true;
```

### `enableVSCode`

**Type:** Boolean
**Required:** No
**Default:** `true`

Enable Visual Studio Code.

```nix
enableVSCode = true;
```

### `enableNVIM`

**Type:** Boolean
**Required:** No
**Default:** `true`

Enable Neovim (NixVim) configuration.

```nix
enableNVIM = true;
```

### `enableAndroid`

**Type:** Boolean
**Required:** No
**Default:** `false`

Enable Android development tools (Android Studio, ADB).

```nix
enableAndroid = true;
```

### `enableDirenv`

**Type:** Boolean
**Required:** No
**Default:** `true`

Enable direnv integration for automatic environment switching.

```nix
enableDirenv = true;
```

### `enableDocker`

**Type:** Boolean
**Required:** No
**Default:** `true`

Enable Docker containerization service.

```nix
enableDocker = true;
```

---

## AI Services

### `enableOllama`

**Type:** Boolean
**Required:** No
**Default:** `false`

Enable Ollama AI model server.

```nix
enableOllama = true;
```

### `enableExposeOllama`

**Type:** Boolean
**Required:** No
**Default:** `false`

Expose Ollama server to the network (0.0.0.0).

```nix
enableExposeOllama = true;
```

---

## Graphics Configuration

### `useNvidiaPrime`

**Type:** Boolean  
**Required:** Yes  
**Default:** `true` (for hybrid graphics laptops)

Enable NVIDIA PRIME for hybrid graphics (Intel + NVIDIA).

- `true` - Enable NVIDIA PRIME offload
- `false` - Disable PRIME (single GPU systems)

```nix
useNvidiaPrime = true;
```

**When to use `true`:**
- Laptops with Intel CPU + NVIDIA GPU
- Want to use integrated graphics by default
- Want option to run apps on NVIDIA when needed

**When to use `false`:**
- Desktop with only NVIDIA GPU
- Desktop with only Intel/AMD GPU
- Single GPU laptops

### `intelBusId`

**Type:** String  
**Required:** If `useNvidiaPrime = true`  
**Example:** `"PCI:0:2:0"`

PCI bus ID for Intel integrated GPU.

**How to find:**

```bash
nix-shell -p pciutils --run "lspci | grep VGA"
```

Output example:
```
00:02.0 VGA compatible controller: Intel Corporation ...
```

Convert `00:02.0` to `PCI:0:2:0`

```nix
intelBusId = "PCI:0:2:0";
```

### `nvidiaBusId`

**Type:** String  
**Required:** If `useNvidiaPrime = true`  
**Example:** `"PCI:2:0:0"` or `"PCI:1:0:0"`

PCI bus ID for NVIDIA GPU.

**How to find:**

```bash
nix-shell -p pciutils --run "lspci | grep -i nvidia"
```

Output example:
```
02:00.0 VGA compatible controller: NVIDIA Corporation ...
```

Convert `02:00.0` to `PCI:2:0:0`

```nix
nvidiaBusId = "PCI:2:0:0";
```

---

## Display Configuration

### `extraMonitorSettings`

**Type:** Multi-line String  
**Required:** No  
**Default:** `""`

Hyprland monitor configuration. Override auto-detection.

**Format:**
```
monitor = OUTPUT, RESOLUTION@REFRESH, POSITION, SCALE
```

**Examples:**

Single monitor (laptop):
```nix
extraMonitorSettings = "
  monitor = eDP-1, 1920x1080@60, auto, 1
  ";
```

Dual monitors (desktop):
```nix
extraMonitorSettings = "
  monitor = DP-1, 2560x1440@144, 0x0, 1
  monitor = HDMI-A-1, 1920x1080@60, 2560x0, 1
  ";
```

Triple monitors:
```nix
extraMonitorSettings = "
  monitor = DP-1, 2560x1440@144, 0x0, 1
  monitor = DP-2, 1920x1080@60, 2560x0, 1
  monitor = DP-3, 1920x1080@60, 2560x1080, 1
  ";
```

**Find monitor names:**
```bash
hyprctl monitors
```

**Leave empty for auto-detection:**
```nix
extraMonitorSettings = "";
```

---

## Theming

### `stylixImage`

**Type:** Path  
**Required:** Yes  
**Example:** `wallpapers/screen.jpg`

Path to wallpaper image used for Stylix theming.

Stylix generates a color scheme from this image and applies it system-wide.

```nix
stylixImage = wallpapers/mywall.jpg;
```

**Supported formats:**
- JPEG (.jpg, .jpeg)
- PNG (.png)
- WebP (.webp)

**Tips:**
- Images with distinct colors work best
- Place wallpapers in `wallpapers/` directory
- Use relative path from flake root

---

## Desktop Environment

### `waybarConfig`

**Type:** Path  
**Required:** Yes  
**Default:** `home/waybar/default.nix`

Path to Waybar configuration file.

```nix
waybarConfig = home/waybar/default.nix;
```

You can create custom Waybar configs:

```nix
waybarConfig = home/waybar/custom-waybar.nix;
```

### `animationSet`

**Type:** Path  
**Required:** Yes  
**Default:** `home/hyprland/animations-end4.nix`

Path to Hyprland animation configuration.

```nix
animationSet = home/hyprland/animations-end4.nix;
```

**Available options:**
- Create your own in `home/hyprland/`
- Modify existing animation files
- Disable animations entirely

---

## Services

### `enableMullvadVPN`

**Type:** Boolean
**Required:** No
**Default:** `false`

Enable Mullvad VPN service and GUI.

```nix
enableMullvadVPN = true;
```

### `enableTailscale`

**Type:** Boolean
**Required:** No
**Default:** `false`

Enable Tailscale mesh VPN networking.

```nix
enableTailscale = true;
```

### `enableCloudflareWarp`

**Type:** Boolean
**Required:** No
**Default:** `false`

Enable Cloudflare Warp client.

```nix
enableCloudflareWarp = true;
```

### `enableOpenFortiVPN`

**Type:** Boolean
**Required:** No
**Default:** `false`

Enable OpenFortiVPN client for legacy SSL VPNs.

```nix
enableOpenFortiVPN = true;
```

### `enableDBGate`

**Type:** Boolean
**Required:** No
**Default:** `false`

Enable DBGate database client.

```nix
enableDBGate = true;
```

### `resticRepository`

**Type:** String  
**Required:** Only if using backups  
**Example:** `"sftp:user@host:/backups/nslapt"`

Restic backup repository location.

**Supported backends:**

Local:
```nix
resticRepository = "/mnt/backup";
```

SFTP:
```nix
resticRepository = "sftp:user@server.com:/backups";
```

S3:
```nix
resticRepository = "s3:s3.amazonaws.com/bucket-name";
```

B2:
```nix
resticRepository = "b2:bucket-name";
```

**Note:** Also configure password file in `modules/services/backup.nix`

---

## Hardware Support

### `printEnable`

**Type:** Boolean  
**Required:** Yes  
**Default:** `true`

Enable printing support (CUPS).

```nix
printEnable = true;  # Enable printers
printEnable = false; # Disable printers
```

### `printDrivers`

**Type:** List of Packages  
**Required:** If `printEnable = true`  
**Example:** `[ pkgs.hplip pkgs.gutenprint ]`

Printer driver packages.

```nix
printDrivers = [ ];  # Auto-detect
printDrivers = [ pkgs.hplip ];  # HP printers
printDrivers = [ pkgs.gutenprint pkgs.epson-escpr ];  # Multiple drivers
```

**Common drivers:**
- `pkgs.hplip` - HP printers
- `pkgs.gutenprint` - Canon, Epson, etc.
- `pkgs.epson-escpr` - Epson ESC/P-R
- `pkgs.brlaser` - Brother laser

### `add_rtl8852cu`

**Type:** Boolean  
**Required:** No  
**Default:** `false`

Add RTL8852CU WiFi driver (for specific USB WiFi adapters).

```nix
add_rtl8852cu = false;  # Don't need driver
add_rtl8852cu = true;   # Add RTL8852CU driver
```

**When to enable:**
- You have an RTL8852CU USB WiFi adapter
- WiFi not working out-of-box

---

## Complete Example

Here's a complete example `variables.nix`:

```nix
{ nixpkgs, ... }:
let
  pkgs = import nixpkgs { system = "x86_64-linux"; };
in
{
  username = "alice";
  hostname = "nslapt";
  system = "x86_64-linux";

  gitUsername = "Alice Smith";
  gitEmail = "alice@example.com";

  terminal = "ghostty";
  browser = pkgs.firefox;

  keyboardLayout = "us";
  consoleKeyMap = "us";

  timeZone = "America/New_York";
  locale = "en_US.UTF-8";

  useNvidiaPrime = true;
  intelBusId = "PCI:0:2:0";
  nvidiaBusId = "PCI:1:0:0";

  stylixImage = wallpapers/nord-mountains.jpg;
  waybarConfig = home/waybar/default.nix;

  animationSet = home/hyprland/animations-end4.nix;

  resticRepository = "sftp:alice@backup.example.com:/backups/laptop";

  extraMonitorSettings = "
    monitor = eDP-1, 1920x1080@144, auto, 1
    ";

  printEnable = true;
  printDrivers = [ pkgs.hplip ];

  add_rtl8852cu = false;
}
```

---

## Validation

After editing `variables.nix`, validate with:

```bash
nix flake check
```

Build without switching:

```bash
sudo nixos-rebuild build --flake .#yourhostname
```

---

## Next Steps

- [[Customization Guide]] - How to use these variables
- [[Per Machine Config]] - Managing multiple machines
- [[Installation]] - Setting up variables during install
