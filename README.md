# waybar-config

A [Waybar](https://github.com/Alexays/Waybar) configuration for Hyprland, Sway, niri, river and dwl. The current layout is v2. The original single bar is kept as v1.

![v2](shots/v2.jpg)

## v2

Two compact floating bars in plain dark grey that take up no screen space:

- **Status strip** (top centre): memory, time and CPU.
- **Workspaces** (left edge): a vertical list of workspaces.

![Status strip](shots/v2-strip.png)

![Workspaces](shots/v2-tags.png)

### Compatibility

| Compositor | Workspaces module |
| --- | --- |
| Hyprland | `workspaces/hyprland.jsonc` |
| Sway | `workspaces/sway.jsonc` |
| niri | `workspaces/niri.jsonc` |
| river | `workspaces/river.jsonc` |
| dwl | `workspaces/dwl.jsonc` (requires the IPC patch) |
| Others | `workspaces/other.jsonc` (any compositor with `ext-workspace`) |

## v1

The original layout: a single bottom bar in brown with workspaces, date and time, and `user@host`.

![v1 bar](shots/v1-bar.png)

![v1 desktop](shots/v1.jpg)

## Requirements

- A recent Waybar release
- [Go Mono Nerd Font](https://www.nerdfonts.com/font-downloads) (falls back to the system monospace font)

## Installation

```sh
git clone https://github.com/owainxyz/waybar-config
cd waybar-config
./install.sh
```

The installer detects your compositor and installs v2. Your existing config is moved to `~/.config/waybar.bak.<timestamp>` first.

| Command | Result |
| --- | --- |
| `./install.sh` | Install v2 for the detected compositor |
| `./install.sh v1` | Install the original v1 layout |
| `./install.sh sway` | Install v2 for a specific compositor |

## Repository layout

| Path | Contents |
| --- | --- |
| `config.jsonc`, `style.css` | v2 configuration |
| `workspaces/` | Per-compositor workspace modules |
| `scripts/` | Helper scripts used by modules |
| `v1/` | Original layout |
| `shots/` | Screenshots |

## License

[MIT](LICENSE)
