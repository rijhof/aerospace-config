# AeroSpace Config

Tiling window manager configuration for macOS. Uses `Ctrl+Alt` as main modifier to avoid conflicts with tmux (`Ctrl+b`) and macOS (`Cmd`).

## Installation

```bash
ln -s ~/projects/aerospace-config/.aerospace.toml ~/.aerospace.toml
```

## Keybindings

### Focus (vim-style)
| Key | Action |
|-----|--------|
| `Ctrl+Alt+H` | Focus left |
| `Ctrl+Alt+J` | Focus down |
| `Ctrl+Alt+K` | Focus up |
| `Ctrl+Alt+L` | Focus right |
| `Ctrl+Alt+Up/Down` | Focus monitor |

### Move Windows
| Key | Action |
|-----|--------|
| `Ctrl+Alt+Shift+H/J/K/L` | Move window |
| `Ctrl+Alt+Shift+1-6` | Move to workspace |
| `Ctrl+Alt+Shift+Tab` | Move workspace to next monitor |

### Workspaces
| Key | Action |
|-----|--------|
| `Ctrl+Alt+1-6` | Switch to workspace |
| `Ctrl+Alt+Tab` | Toggle last workspace |

### Layout
| Key | Action |
|-----|--------|
| `Ctrl+Alt+/` | Toggle tiles layout |
| `Ctrl+Alt+,` | Toggle accordion layout |
| `Ctrl+Alt+F` | Fullscreen |
| `Ctrl+Alt+-/=` | Resize |

### Service Mode (`Ctrl+Alt+S`)
| Key | Action |
|-----|--------|
| `Esc` | Reload config & exit |
| `R` | Flatten workspace |
| `F` | Toggle floating |
| `Backspace` | Close other windows |
| `B` | Balance sizes |
| `H/J/K/L` | Join with adjacent |

## Sketchybar Integration

Config notifies sketchybar on workspace changes via `aerospace_workspace_change` event.
