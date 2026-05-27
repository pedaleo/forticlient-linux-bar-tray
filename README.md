# forticlient-linux-bar-tray

FortiClient VPN on Linux doesn't include a system tray icon or bar widget — unlike macOS and Windows. This project provides a simple `nmcli` wrapper that makes FortiClient VPN visible to any bar/panel widget that uses NetworkManager to display VPN status.

## How it works

FortiClient creates a `fctvpn*` network interface when connected, but registers it as type `tun` in NetworkManager. Most bar widgets (Noctalia, waybar, eww, etc.) only look for connections of type `vpn` or `wireguard`.

This wrapper:
1. Intercepts `nmcli` output and reports `fctvpn*` interfaces as type `vpn`
2. Checks if the interface is actually UP (`LOWER_UP`) to determine connection status
3. Presents a single "FortiClient VPN" entry to the widget
4. Handles connect/disconnect actions from the widget (opens FortiClient GUI or disconnects via CLI)

## Requirements

- Linux with NetworkManager
- FortiClient VPN installed (typically at `/opt/forticlient/`)
- A bar/panel with a VPN widget that reads from `nmcli` (Noctalia, waybar, etc.)

## Installation

```bash
# Copy the wrapper
cp nmcli ~/.local/bin/nmcli
chmod +x ~/.local/bin/nmcli

# Ensure ~/.local/bin is in your PATH before /usr/bin
# Add to your shell profile (~/.bashrc, ~/.zshrc, etc.):
export PATH="$HOME/.local/bin:$PATH"
```

If your bar is launched via a window manager (e.g., niri), make sure the PATH is set before launching it:

```kdl
// Example for niri (~/.config/niri/cfg/autostart.kdl)
spawn-sh-at-startup "PATH=$HOME/.local/bin:$PATH qs -c noctalia-shell"
```

## Bar configuration examples

### Noctalia

Add the VPN widget to your bar in `~/.config/noctalia/settings.json`:

```json
{
    "displayMode": "alwaysShow",
    "id": "VPN"
}
```

### Waybar

```json
"custom/vpn": {
    "exec": "if nmcli -t -f NAME,TYPE,DEVICE connection show | grep 'vpn' | grep -v ':--$'; then echo '{\"text\": \"FortiClient VPN\", \"class\": \"connected\"}'; else echo '{\"text\": \"\", \"class\": \"disconnected\"}'; fi",
    "return-type": "json",
    "interval": 5
}
```

## Behavior

| VPN State    | Widget shows                          |
|-------------|---------------------------------------|
| Connected   | Shield icon + "FortiClient VPN" text  |
| Disconnected| Shield icon only (or hidden)          |

- **Click "Connect"** → Opens FortiClient GUI (authentication required)
- **Click "Disconnect"** → Runs `forticlient-cli vpn disconnect`

## How it works (technical)

The wrapper intercepts `nmcli` calls:

- For listing connections: replaces `:tun:fctvpn*` with `:vpn:fctvpn*` (if UP) or `:vpn:--` (if DOWN)
- For connect/disconnect commands targeting the synthetic UUID: delegates to FortiClient CLI/GUI instead

Other VPN connections (OpenVPN, WireGuard, etc.) pass through unmodified.

## License

MIT
