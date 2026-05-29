# Hyprland Configuration

Complete guide to NullOS's Hyprland configuration, keybindings, and customization.

## Overview

NullOS uses Hyprland, a modern dynamic tiling Wayland compositor. Configuration is split across multiple files for better organization.

**Configuration Location:** `home/hyprland/`

---

## Configuration Files

### `default.nix`

Main entry point that imports all other Hyprland configs.

### `hyprland.nix`

Core Hyprland settings:
- General appearance
- Gaps and borders
- Decoration (shadows, blur, rounding)
- Cursor settings
- Layout rules

### `binds.nix`

All keybindings for:
- Applications
- Window management
- Workspace switching
- Media controls
- System functions

### `windowrules.nix`

Window-specific rules:
- Floating windows
- Workspace assignments
- Opacity rules
- Size and position

### `animations-end4.nix`

Animation configuration:
- Window animations
- Workspace transitions
- Fade effects
- Bezier curves

### `env.nix`

Environment variables:
- Wayland settings
- Qt/GTK configuration
- Hardware acceleration
- Cursor theme

### `hypridle.nix`

Idle management:
- Screen timeout
- Automatic locking
- Suspend rules

### `hyprlock.nix`

Screen lock configuration:
- Lock screen appearance
- Background image
- Input fields

### `pyprland.nix`

Pyprland scratchpads and extensions:
- Dropdown terminal
- Quick access windows

---

## Essential Keybindings

Press **`SUPER + K`** to view all keybindings in a searchable menu!

### Core Applications

| Key | Action |
|-----|--------|
| `SUPER + Return` | Terminal (Ghostty) |
| `SUPER + SHIFT + Return` | App launcher (Rofi) |
| `SUPER` (tap twice) | App launcher |
| `SUPER + W` | Web browser |
| `SUPER + E` | File manager (Dolphin) |
| `SUPER + Y` | Yazi file manager |
| `SUPER + C` | VSCode |
| `SUPER + D` | Dolphin file manager |
| `SUPER + M` | Audio mixer (Pavucontrol) |
| `SUPER + T` | Scratchpad terminal (dropdown) |
| `SUPER + #` | VPN scratchpad |
| `SUPER + S` | Screenshot tool |
| `F8` | Display settings (nwg-displays) |

### Window Management

| Key | Action |
|-----|--------|
| `SUPER + Q` | Close window |
| `SUPER + F` | Toggle fullscreen |
| `SUPER + SHIFT + F` | Toggle floating |
| `SUPER + ALT + F` | Toggle all float on workspace |
| `SUPER + P` | Pseudo-tile mode |
| `SUPER + SHIFT + I` | Toggle split direction |

### Focus Movement

| Key | Action |
|-----|--------|
| `SUPER + H/J/K/L` | Move focus (Vim keys) |
| `SUPER + Arrow Keys` | Move focus (arrows) |
| `ALT + Tab` | Cycle windows |

### Window Movement

| Key | Action |
|-----|--------|
| `SUPER + SHIFT + H/J/K/L` | Move window (Vim) |
| `SUPER + SHIFT + Arrows` | Move window (arrows) |

### Window Swapping

| Key | Action |
|-----|--------|
| `SUPER + ALT + H/J/K/L` | Swap windows (Vim) |
| `SUPER + ALT + Arrows` | Swap windows (arrows) |

### Workspaces

| Key | Action |
|-----|--------|
| `SUPER + 1-9/0` | Switch to workspace 1-10 |
| `SUPER + SHIFT + 1-9/0` | Move window to workspace |
| `SUPER + CTRL + Left/Right` | Previous/next workspace |
| `SUPER + Mouse Wheel` | Scroll workspaces |
| `SUPER + SPACE` | Toggle special workspace |
| `SUPER + SHIFT + SPACE` | Move to special workspace |

### Mouse Bindings

| Key | Action |
|-----|--------|
| `SUPER + Left Click` | Move window |
| `SUPER + Right Click` | Resize window |

### Media Controls

| Key | Action |
|-----|--------|
| `XF86AudioPlay` | Play/pause |
| `XF86AudioNext` | Next track |
| `XF86AudioPrev` | Previous track |
| `XF86AudioRaiseVolume` | Volume up |
| `XF86AudioLowerVolume` | Volume down |
| `XF86AudioMute` | Mute/unmute |
| `XF86MonBrightnessUp` | Brightness up |
| `XF86MonBrightnessDown` | Brightness down |

---

## Customizing Keybindings

Edit `home/hyprland/binds.nix`:

### Adding a New Keybinding

```nix
bind = [
  # Existing bindings...
  
  # Add your custom binding
  "SUPER, B, exec, firefox"  # Open Firefox
  "SUPER, N, exec, nautilus" # Open Nautilus
];
```

### Changing Existing Keybindings

```nix
bind = [
  # Change terminal from ghostty to kitty
  "SUPER,Return,exec,kitty"  # Instead of ${vars.terminal}
  
  # Change browser key
  "SUPER,B,exec,${vars.browser.meta.mainProgram}"  # Instead of SUPER+W
];
```

### Modifier Keys

- `SUPER` - Windows/Super key
- `SHIFT` - Shift key
- `CTRL` or `CONTROL` - Control key
- `ALT` - Alt key

Combine with spaces: `SUPER SHIFT`, `CTRL ALT`

### Special Keys

- `Return` - Enter
- `SPACE` - Spacebar
- `Tab` - Tab key
- Numbers: `1`, `2`, `3`, etc.
- Arrows: `left`, `right`, `up`, `down`
- Function keys: `F1`, `F2`, etc.

### Execute Commands

```nix
bind = [
  "SUPER, T, exec, command-here"
];
```

### Hyprland Actions

```nix
bind = [
  "SUPER, Q, killactive,"           # Close window
  "SUPER, F, fullscreen,"           # Fullscreen
  "SUPER, V, togglefloating,"       # Toggle floating
  "SUPER, P, pseudo,"               # Pseudo-tile
  "SUPER, 1, workspace, 1"          # Switch workspace
  "SUPER SHIFT, 1, movetoworkspace, 1"  # Move to workspace
];
```

---

## Window Rules

Window rules control how specific applications behave.

### Location

Edit `home/hyprland/windowrules.nix`

### Syntax (NullOS Special)

NullOS uses a streamlined syntax for window rules that makes them easier to read.
Format: `"match:<field> <regex>, <action> <value>"`

**Examples:**

```nix
windowrule = [
  # Float a specific window
  "match:class ^(pavucontrol)$, float on"
  
  # Set size and center
  "match:class ^(pavucontrol)$, size 800 600"
  "match:class ^(pavucontrol)$, center on"
  
  # Workspace assignment
  "match:class ^(firefox)$, workspace 2"
  
  # Tagging (Group multiple apps)
  "match:class ^(firefox|chromium)$, tag +browser"
  "match:tag browser*, opacity 1.0 1.0"
];
```

### Rule Types

#### Float Specific Windows

```nix
"match:class ^(pavucontrol)$, float on"
"match:title ^(Picture-in-Picture)$, float on"
```

#### Set Window Size

```nix
"match:class ^(pavucontrol)$, size 800 600"
```

#### Center Window

```nix
"match:class ^(pavucontrol)$, center on"
```

#### Workspace Assignment

```nix
"match:class ^(firefox)$, workspace 2"
"match:class ^(discord)$, workspace 3"
```

#### Opacity Rules

```nix
"match:class ^(code)$, opacity 0.9 0.9"
```

#### Tiling Rules

```nix
"match:class ^(Spotify)$, tile on"
```

#### Initial Position

```nix
"match:class ^(pavucontrol)$, move 100 100"
```

### Finding Window Class/Title

Run in terminal:

```bash
hyprctl clients
```

Or hover over a window and press `SUPER + K` to see properties.

---

## Animation Customization

### Using Existing Animation Set

```nix
# In machines/{hostname}/default.nix
animationSet = home/hyprland/animations-end4.nix;
```

### Creating Custom Animations

Create `home/hyprland/animations-custom.nix`:

```nix
{
  wayland.windowManager.hyprland.settings = {
    animations = {
      enabled = true;
      
      bezier = [
        "wind, 0.05, 0.9, 0.1, 1.05"
        "winIn, 0.1, 1.1, 0.1, 1.1"
        "winOut, 0.3, -0.3, 0, 1"
        "liner, 1, 1, 1, 1"
      ];
      
      animation = [
        "windows, 1, 6, wind, slide"
        "windowsIn, 1, 6, winIn, slide"
        "windowsOut, 1, 5, winOut, slide"
        "windowsMove, 1, 5, wind, slide"
        "border, 1, 1, liner"
        "borderangle, 1, 30, liner, loop"
        "fade, 1, 10, default"
        "workspaces, 1, 5, wind"
      ];
    };
  };
}
```

Update `machines/{hostname}/default.nix`:

```nix
animationSet = home/hyprland/animations-custom.nix;
```

### Disabling Animations

```nix
{
  wayland.windowManager.hyprland.settings = {
    animations = {
      enabled = false;
    };
  };
}
```

---

## General Settings

Edit `home/hyprland/hyprland.nix` for core settings:

### Gaps and Borders

```nix
general = {
  gaps_in = 5;
  gaps_out = 10;
  border_size = 2;
  "col.active_border" = "rgba(33ccffee) rgba(00ff99ee) 45deg";
  "col.inactive_border" = "rgba(595959aa)";
};
```

### Decoration

```nix
decoration = {
  rounding = 10;
  
  blur = {
    enabled = true;
    size = 3;
    passes = 1;
  };
  
  drop_shadow = true;
  shadow_range = 4;
  shadow_render_power = 3;
  "col.shadow" = "rgba(1a1a1aee)";
};
```

### Input Settings

```nix
input = {
  kb_layout = "us";
  kb_variant = "";
  kb_options = "";
  
  follow_mouse = 1;
  
  touchpad = {
    natural_scroll = true;
    tap-to-click = true;
  };
  
  sensitivity = 0;  # -1.0 to 1.0
};
```

### Gestures

```nix
gestures = {
  workspace_swipe = true;
  workspace_swipe_fingers = 3;
  workspace_swipe_distance = 300;
};
```

---

## Monitor Configuration

### Auto-Detection

Leave `extraMonitorSettings` empty in `machines/{hostname}/default.nix`:

```nix
extraMonitorSettings = "";
```

### Manual Configuration

```nix
extraMonitorSettings = "
  monitor = DP-1, 2560x1440@144, 0x0, 1
  monitor = HDMI-A-1, 1920x1080@60, 2560x0, 1
  ";
```

### Monitor Properties

Format: `monitor = NAME, RESOLUTION@REFRESH, POSITION, SCALE`

**Examples:**

Laptop screen:
```
monitor = eDP-1, 1920x1080@60, auto, 1
```

4K monitor with scaling:
```
monitor = DP-1, 3840x2160@60, auto, 1.5
```

Vertical monitor:
```
monitor = DP-2, 1920x1080@60, 2560x0, 1, transform, 1
```

Disable monitor:
```
monitor = HDMI-A-1, disable
```

### Find Monitor Names

```bash
hyprctl monitors
```

### Runtime Configuration

Test monitor settings without rebuild:

```bash
hyprctl keyword monitor "DP-1,2560x1440@144,0x0,1"
```

Use `nwg-displays` GUI (press `F8`).

---

## Environment Variables

Edit `home/hyprland/env.nix`:

### Wayland Environment

```nix
env = [
  "XCURSOR_SIZE,24"
  "XCURSOR_THEME,Adwaita"
  "QT_QPA_PLATFORM,wayland"
  "QT_QPA_PLATFORMTHEME,qt6ct"
  "MOZ_ENABLE_WAYLAND,1"
  "GDK_BACKEND,wayland"
];
```

### NVIDIA-Specific

```nix
env = [
  "LIBVA_DRIVER_NAME,nvidia"
  "XDG_SESSION_TYPE,wayland"
  "GBM_BACKEND,nvidia-drm"
  "__GLX_VENDOR_LIBRARY_NAME,nvidia"
  "WLR_NO_HARDWARE_CURSORS,1"
];
```

---

## Scratchpads (Pyprland)

Edit `home/hyprland/pyprland.nix`:

### Dropdown Terminal

```nix
scratchpads = {
  term = {
    command = "ghostty --class scratchpad";
    animation = "fromTop";
    size = "75% 60%";
    margin = 50;
  };
};
```

Toggle with `SUPER + T`

### Custom Scratchpad

```nix
scratchpads = {
  music = {
    command = "spotify";
    animation = "fromRight";
    size = "40% 90%";
  };
};
```

Add keybind in `binds.nix`:

```nix
bind = [
  "SUPER, G, exec, pypr toggle music"
];
```

---

## Idle and Lock

### Idle Configuration

Edit `home/hyprland/hypridle.nix`:

```nix
services.hypridle = {
  enable = true;
  settings = {
    general = {
      lock_cmd = "hyprlock";
      before_sleep_cmd = "hyprlock";
    };
    
    listener = [
      {
        timeout = 300;  # 5 minutes
        on-timeout = "hyprlock";
      }
      {
        timeout = 600;  # 10 minutes
        on-timeout = "systemctl suspend";
      }
    ];
  };
};
```

### Lock Screen

Edit `home/hyprland/hyprlock.nix`:

```nix
programs.hyprlock = {
  enable = true;
  settings = {
    background = {
      path = "screenshot";
      blur_passes = 3;
      blur_size = 8;
    };
    
    input-field = {
      size = "300, 50";
      position = "0, -80";
      outline_thickness = 2;
      fade_on_empty = false;
    };
  };
};
```

---

## Startup Applications

Add to `home/hyprland/hyprland.nix`:

```nix
exec-once = [
  "waybar"
  "swaync"
  "swayosd-server"
  "hypridle"
  "pypr"
  
  # Add custom startup apps
  "discord --start-minimized"
  "spotify"
  "[workspace 1 silent] firefox"
];
```

---

## Tips & Tricks

### List All Options

```bash
hyprctl getoption all
```

### Reload Configuration

Configuration reloads automatically, or:

```bash
hyprctl reload
```

### Debugging

Enable debug logging:

```nix
debug = {
  overlay = false;
  damage_tracking = 2;
};
```

View logs:

```bash
journalctl --user -u hyprland -f
```

### Performance Optimization

```nix
decoration = {
  blur = {
    enabled = false;  # Disable blur for performance
  };
  drop_shadow = false;
};

animations = {
  enabled = false;  # Disable animations
};
```

---

## Advanced Features

### Submaps

Create mode-specific bindings:

```nix
bind = [
  "SUPER, R, submap, resize"
];

submap = "resize";
binde = [
  ", right, resizeactive, 10 0"
  ", left, resizeactive, -10 0"
  ", up, resizeactive, 0 -10"
  ", down, resizeactive, 0 10"
  ", escape, submap, reset"
];
submap = "reset";
```

### Plugins

NullOS doesn't include plugins by default, but you can add them:

```nix
# In flake inputs
hyprland-plugins.url = "github:hyprwm/hyprland-plugins";

# In configuration
wayland.windowManager.hyprland = {
  plugins = [
    inputs.hyprland-plugins.packages.${pkgs.system}.borders-plus-plus
  ];
};
```

---

## Troubleshooting

### Keybinds Not Working

1. Check for conflicts: `hyprctl binds`
2. Verify syntax in `binds.nix`
3. Reload: `hyprctl reload`

### Screen Tearing

```nix
general = {
  allow_tearing = false;
};

windowrulev2 = immediate, class:^(game)$  # For specific apps
```

### Cursor Issues

```nix
env = [
  "WLR_NO_HARDWARE_CURSORS,1"
];

cursor = {
  no_hardware_cursors = true;
};
```

---

## Next Steps

- [[Waybar]] - Customize your status bar
- [[Rofi]] - Configure application launcher
- [[Customization Guide]] - General customization
- [[Theming]] - Appearance customization
